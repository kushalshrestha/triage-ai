# AI architecture

This is the document that does the most work in an interview — it's
where "I called an API" becomes "I engineered a system." Fill each
section in as the corresponding build phase lands; don't leave this
as placeholder text by the time you're presenting the project.

## RAG design
- **Retrieval evolution, at a glance (full story in ADR-0016):**
  pure vector search (ADR-0007) → hybrid search added, no proven
  benefit (ADR-0013) → contextual retrieval added, no proven benefit,
  Claude dropped as a cost with nothing to show for it (ADR-0015) →
  cross-encoder re-ranking added, targeted directly at a real
  diagnosed failure (ADR-0014), partially fixed it but introduced two
  new regressions and a net-worse MRR (ADR-0016). Three different,
  individually well-reasoned techniques, all correctly implemented and
  rigorously measured, none showing a net win on this project's actual
  data — the measurement infrastructure (ADR-0012) proving that
  honestly, including when the result isn't the one hoped for, is the
  actual point of this phase sequence.
- **Chunking strategy:** fixed-size character windows, 800 characters
  with 100-character overlap (`app/rag/chunking.py`). No tokenizer
  dependency, fully deterministic. See ADR-0007 for why, and for the
  semantic-chunking alternative considered and deferred.
- **Embedding model:** `sentence-transformers`/`all-MiniLM-L6-v2`
  (384-dim), run in-process in the `api` container — not Ollama, despite
  the "Ollama-hosted for local work" framing elsewhere in this doc; see
  ADR-0007 for the disk-budget reasoning. `doc_chunks.embedding` is
  `vector(384)`.
- **Contextual retrieval (Phase 12, ADR-0015):** opt-in, off by
  default — `ingest_document(..., use_contextual_retrieval=True,
  contextualization_provider="ollama"|"claude"|"heuristic")` prepends a
  blurb situating each chunk within its parent document before
  embedding, but only for documents that produced more than one chunk
  (a single chunk already contains 100% of its own context). Given
  almost every document in this project's corpus is single-chunk, this
  triggers rarely by design. Three providers, all measured (not
  reasoned about) on the one multi-section document built to test
  this: recall@3 = 1.0 for all four configurations (including doing
  nothing); MRR@3 was 0.90 without contextualization, 0.90 with Ollama
  (`llama3.2:1b`, tying the baseline), 0.87 with Claude, and 0.80 with
  a zero-cost title+position heuristic — the heuristic actively hurt,
  diagnosed directly: its near-identical boilerplate across a
  document's chunks pulls their embeddings toward each other instead
  of distinguishing them. **Claude is deliberately not used** — no
  provider beat doing nothing, so paying for Claude bought nothing;
  default is `"ollama"` (free, ties the baseline) despite being ~4x
  slower than Claude here (~37s vs ~9s for a 3-chunk document,
  `keep_alive: 0`'s per-chunk reload cost) — acceptable since this path
  triggers rarely. Not enabled by default given no evidence any
  provider helps yet; the generated blurb is stored separately
  (`doc_chunks.context_prefix`), never mixed into `content`.
- **Retrieval:** hybrid search as of Phase 10 (`app/rag/retrieval.py`,
  see ADR-0013) — top-10 candidates from cosine-similarity search
  against `doc_chunks.embedding` plus top-10 from Postgres full-text
  search (`to_tsvector`/`plainto_tsquery`/`ts_rank`, backed by a GIN
  index), fused via Reciprocal Rank Fusion (k=60) down to the final
  top-k=3, joined to originating `knowledge_docs`. The returned score
  is always real cosine similarity (never the RRF fusion score) —
  `app/agent/orchestrator.py`'s routing thresholds depend on that. k=3
  is still the starting value; `tests/evals/test_retrieval_eval.py` is
  the mechanism for tuning it with actual numbers later.
- **Cross-encoder re-ranking (Phase 13, ADR-0016):** opt-in, off by
  default — `retrieve_relevant_chunks(..., use_reranking=True)`
  re-orders the RRF candidate pool with `cross-encoder/ms-marco-MiniLM-L6-v2`
  (`app/rag/rerank.py`) before taking the final top-k. Unlike hybrid
  search and contextual retrieval, this was aimed directly at a
  specific diagnosed failure (ADR-0014's crowded-out "return policy"
  query), not a general technique applied on spec — and it partially
  worked: that exact query recovered from a miss to rank 3. But two
  other queries regressed (one from rank 1 to a complete miss), netting
  MRR@3 from 0.917 to 0.852 on the real 89-doc corpus despite recall@3
  staying flat at 17/18. Off by default given the net result, same
  reasoning as hybrid search and contextual retrieval.
- **Ingestion hardening (Phase 14, ADR-0017):** `POST /knowledge`
  no longer blocks on the full chunk/embed pipeline — it creates the
  `KnowledgeDoc` row (status `processing`) and returns immediately,
  backgrounding the slow work via FastAPI `BackgroundTasks`. Chosen
  over a fixed document-size cap (a client's legitimate document can
  be arbitrarily large) and over standing up a real task queue
  (Celery/arq — more infrastructure than this project's scale
  justifies yet); the honest tradeoff is no durability/retry if the
  process crashes mid-task, documented rather than glossed over. Every
  test/eval across Phases 9-13 still calls `ingest_document()` directly
  and synchronously — unchanged. New docs submitted through the API
  also start `pending_review` and are invisible to
  `retrieve_relevant_chunks()` until an admin approves them
  (`POST /knowledge/{id}/approve`/`/reject`) — closes threat-model
  item #8 (malicious/poisoned document injection).
- **Faithfulness / grounded retrieval (Phase 16, ADR-0019):** drafts
  are forced via Claude tool-use (`_DRAFT_TOOL` in
  `app/agent/drafting.py`, `tool_choice: submit_draft`) to return
  structured `cited_chunk_indices` alongside the reply — not free-text
  citation markers. `generate_draft()` rejects an out-of-range index,
  and (as of ADR-0019) rejects an empty citation list whenever context
  was available, forcing an escalation rather than surfacing an
  unverifiable reply. The independent groundedness judge
  (`app/agent/judge.py::assess_groundedness`, ADR-0009) is checked
  against **only the cited chunks**, not the full retrieved pool — a
  reply citing chunk 0 while actually drawing on chunk 2 no longer
  passes just because chunk 2 happens to be in the pool. Measured, not
  assumed: `tests/evals/test_groundedness_eval.py` shows the same
  reply passes when checked against a pool containing a supporting
  chunk, but correctly fails when checked against only a
  deliberately-misleading cited chunk — the concrete case pool-wide
  checking would have missed. `retrievals.cited` persists which chunk
  was actually cited (distinct from rank/similarity — verified live
  against the running API: the rank-1, highest-similarity chunk was
  *not* the one Claude cited in one real run), and the reviewer-facing
  UI (`TicketDetailPage.tsx`) now shows the actual cited source title
  + excerpt instead of a bare count.

## Agent design
- **Decision space:** auto-respond / draft-for-review / escalate,
  implemented in `app/agent/orchestrator.py::run_triage`, triggered
  manually via `POST /tickets/{id}/triage` (not automatic on ticket
  creation — see ADR-0008 for the cost/latency reasoning).
- **Tool calls:** `app/agent/tools.py::get_account_context` — requester
  account age and prior ticket count, both already in the schema. Folds
  into the Claude drafting prompt and into `agent_decisions.reasoning`;
  does not change the routing decision itself.
- **Confidence threshold:** routing comes from the top RAG retrieval's
  cosine similarity (not a separate model call — see ADR-0008 for why).
  `< 0.5` → escalate, `0.5–0.8` → draft-for-review, `≥ 0.8` →
  auto-respond — no longer just "starting guesses": Phase 18 (ADR-0021)
  finally did the real-accuracy revisit ADR-0008 named as future work,
  measuring **15/15 (1.0)** on a real, verified 15-example golden set
  against the MakTek corpus (`tests/evals/test_triage_routing_eval.py`,
  free — routing only depends on retrieval, not Claude). No threshold
  change was warranted.
- **Citation-scoped routing confidence (Phase 18, ADR-0021):** the
  thresholds above are checked again, post-draft, against the chunk(s)
  actually cited (`app/agent/orchestrator.py::citation_meets_confidence_bar`)
  — not just the top-retrieved chunk, which can differ from what
  Claude actually used (confirmed live in ADR-0019's Consequences). An
  `auto_respond` decision downgrades to `draft_for_review` if the
  *cited* chunk's own similarity falls short, logged as a new
  `GuardrailCheckType.CITATION_CONFIDENCE` check. Deliberately kept
  deterministic/numeric rather than adding an LLM-decided confidence
  step — Phase 17 (ADR-0020) just measured a real reliability ceiling
  in this project's local judge model on a comparably nuanced task,
  which argues against giving it more autonomy here, not less.

## Model routing (LLMOps)
- **Ollama (local):** `llama3.2:1b`, used for routine ticket
  classification (`app/agent/classify.py`) — a category label
  (billing/bug/account/feature_request) that's informational (tracked
  via `tests/evals/test_classification_eval.py`) and doesn't drive
  routing.
- **Model routing validated (Phase 19, ADR-0022):** the Ollama/Claude
  classification split was previously justified by intuition only —
  measured for the first time against a real (and separately
  corrected — the original golden set was inflated by near-duplicate
  few-shot examples) 12-example golden set:
  `classify_ticket(text, provider=...)` now supports both
  (`"ollama"`|`"claude"`, mirroring `contextualize.py`'s multi-provider
  pattern). **Real result: Ollama 0.67 accuracy vs. Claude 1.00** — a
  genuine, meaningful gap, not a tie like every prior provider
  comparison in this project. Ollama's misses are a real capability
  ceiling (a bare `"support"` response for harder tickets, not one of
  the 4 valid categories) — three prompt variants were tried and none
  fixed it. Initial conclusion: keep Ollama as the default anyway,
  since classification is informational-only (doesn't drive
  auto-respond/draft-for-review/escalate) and runs on 100% of triage
  volume, unlike drafting's partial volume — refined by Phase 20
  below, not reversed.
- **Classification fallback routing (Phase 20, ADR-0023):** Ollama's
  misses turned out self-detecting — it sometimes returns a bare word
  (e.g. `"support"`) that isn't one of the 4 valid categories, and the
  code already knows this at the moment it happens.
  `classify_ticket_with_fallback()` (what `orchestrator.py` actually
  calls) tries Ollama first and only calls Claude for that one ticket
  when Ollama's own output didn't parse. **Real result: 1.00 accuracy
  (matches Claude-only) at a 58% Claude-call rate** — not the ~33%
  informally estimated before measuring; a real, meaningful reduction
  from 100% volume, not an elimination of it. Latency on the fallback
  path is additive (~6.6s Ollama + ~0.7s Claude, sequentially), stated
  plainly rather than hidden. Verified live against the running API,
  not just the eval — a real ticket's `reasoning` field showed
  `"(Claude fallback)"` when it fired.
- **Claude (hosted):** `claude-haiku-4-5-20251001` (configurable via
  `Settings.claude_model_name`), used for grounded draft generation
  (`app/agent/drafting.py`) once retrieval similarity clears the
  draft-for-review/auto-respond threshold. Split rationale: classifying
  a ticket into one of four labels is exactly the "routine, cheap,
  local" work Ollama is for; drafting a coherent, grounded reply from
  retrieved context is the "complex generation" work worth paying for.
- **Routing decision data:** `agent_decisions` now carries
  `total_latency_ms`, `claude_input_tokens`, and `claude_output_tokens`
  per decision (ADR-0010), alongside `model_used`.
  `scripts/cost_report.py` (`docker compose exec api python
  scripts/cost_report.py`) prints the Ollama-vs-Claude comparison
  `project-brief.md` asks for — a historical report generator, not
  live per-call tracing; see the next bullet for that.
- **Tracing/observability (Phase 27, ADR-0030):** real per-call
  tracing now exists — OpenTelemetry instrumentation (GenAI semantic
  conventions: `gen_ai.system`, `gen_ai.request.model`,
  `gen_ai.usage.input_tokens`/`output_tokens`) across every model-call
  site, exported to self-hosted Jaeger (`docker compose`, UI at
  `localhost:16686`) rather than project-brief.md's named Langfuse —
  Langfuse's current self-hosted footprint is a bigger infra lift than
  this project's scale justifies (same reasoning as ADR-0017's
  deferred task queue), and OTel's vendor neutrality means the backend
  can change later without touching instrumentation code. One real
  trace: `run_triage` → `ollama_generate` → `claude_classify` →
  `claude_generate_draft` → `claude_assess_groundedness`, each with
  real token counts — the `ollama_generate`/`claude_classify`
  sequence visibly shows ADR-0023's classification fallback firing in
  real time, not just inferable after the fact from `model_used`.
  `scripts/cost_report.py` stays as-is — historical aggregation and
  live tracing answer different questions, not a replacement
  relationship.
- **Prompt versioning (Phase 21, ADR-0024):** each prompt
  (`app/agent/classify.py`, `drafting.py`, `judge.py`,
  `contextualize.py`) has a `PROMPT_VERSION` constant, recorded on
  `eval_runs.prompt_version` every eval run (ADR-0010) — but every one
  is still `"v1"`, and every real prompt-variant experiment this
  session (ADR-0020's 3 groundedness rewrites, ADR-0022's 3
  classification variants) bypassed the mechanism entirely, run as
  throwaway scripts instead. The regression-baseline snapshot below
  closes that gap for real use going forward. Not yet recorded on
  `agent_decisions` itself — no column for it there, and not needed
  yet with one version per prompt actually shipped.

## Evaluation framework
- **Golden set:** every set is real, hand-verified data (each example
  checked against actual model/retrieval behavior before being
  committed, not just assumed correct) but smaller than
  project-brief.md's "50-100 labeled tickets" target — classification
  25 (Phase 30, up from 12), groundedness 22 (up from 11), draft
  quality 24 (up from 12), retrieval 12 (synthetic) + 18 (real corpus),
  triage routing 28 (up from 15), safety/red-team 26 (Phase 28,
  ADR-0031), PII 18 (Phase 29, ADR-0032). Only retrieval's real-corpus
  set (Phase 11, ADR-0014) uses external real-world data (MakTek's
  public FAQ dataset); the rest are hand-crafted, deliberately
  including hard/ambiguous cases rather than only easy ones. Phase 30
  (ADR-0033) roughly doubled the 4 most-under-target sets — real
  progress, still below "50-100" — see Known limitations in
  `docs/results.md`.
- **Metrics:** classification accuracy (`test_classification_eval.py`),
  retrieval recall@k and MRR@k (`test_retrieval_eval.py`), RAG
  faithfulness/groundedness (`test_groundedness_eval.py`), **draft
  quality (`test_draft_quality_eval.py`, Phase 22, ADR-0025)**, triage
  routing accuracy (`test_triage_eval.py`) — each asserts against a
  hardcoded threshold in its own test file. A run below threshold
  fails its test and blocks CI. Classification, groundedness, and
  draft quality also check against a real, committed regression-
  baseline snapshot (`tests/evals/regression_baseline.json`, ADR-0024)
  — a genuinely different check from the flat threshold: a prompt
  change can still clear the flat floor while being a real regression
  against the previously-committed score (demonstrated live in
  ADR-0024 — a deliberately-worse variant measured exactly at the flat
  threshold, which alone would have passed it).
- **Draft quality judge (Phase 22, ADR-0025):** `app/agent/quality.py::assess_draft_quality`
  — a 1-5 rating (`docs/testing-strategy.md` has named this exact
  "LLM-as-judge quality >= 4/5" design since early in the project;
  never built until now), evals-layer only, not wired into
  `orchestrator.py`. Real result: **consistency_rate=1.00,
  reliable_accuracy=0.917** (±1 tolerance) on Ollama — genuinely more
  reliable than the groundedness judge's 0.636 (ADR-0020), the
  opposite of what was expected going in. No Claude comparison was
  needed as a result.
- **Retrieval eval detail:** `tests/evals/retrieval_golden_set.jsonl`
  (12 queries as of Phase 10, up from 8) references expected answers as
  `(doc_title, doc_source, chunk_index)` tuples rather than DB chunk
  ids, since ids aren't stable across re-ingestion — see ADR-0012.
  Recall@3 and MRR@3 are logged as separate `EvalRun` rows
  (`run_type=RETRIEVAL`, distinguished by `details.metric`). Current
  measured result, vector-only vs. hybrid, on the same golden set
  (ADR-0013): **recall@3 = 1.0 / MRR@3 = 1.0 for both** — hybrid search
  (Phase 10) does not show a measurable improvement over pure vector
  search here, even on cases (exact error codes, near-duplicate plan
  names) specifically built to expose vector search's theoretical weak
  spot. Recorded honestly as "not proven on this test," not "doesn't
  work" — this project's corpus and embedding model are both too
  small/too capable, together, to have headroom left for hybrid fusion
  to demonstrate value; a larger, noisier, more realistic knowledge
  base is the condition under which it's expected to actually help.
- **Real-data retrieval eval (Phase 11, ADR-0014):**
  `tests/evals/test_retrieval_eval_real_corpus.py` runs the same
  recall@k/MRR@k measurement against a real, public dataset (MakTek
  Customer Support FAQs, Apache 2.0, deduplicated to 89 genuinely
  unique Q&A pairs — see ADR-0014 for a real data-quality finding: the
  source file repeated 10 questions 12-13x each) instead of the
  synthetic 9-doc corpus. This finally produced non-perfect, headroom-
  bearing numbers: **recall@3 = 0.94, MRR@3 = 0.92** (18 queries), with
  one real, fully-diagnosed miss (a generic "return policy" query
  crowded out of the top-3 by three of the corpus's 17 near-duplicate
  specific-condition return FAQs) and one real rank-2 near-miss. Phase
  12 (contextual retrieval) gets compared against this real baseline
  going forward, not the perfect synthetic one.
- **CI gate:** `.github/workflows/ci.yml`'s `eval-smoke` job runs every
  free eval (no Claude call — `@pytest.mark.costly` marks the one that
  isn't) blocking on every PR; `eval-full` runs everything, including
  the real Claude-calling triage eval, nightly + on manual dispatch
  only, to keep CI's Claude spend bounded.
- **Groundedness judge reliability (Phase 17, ADR-0020):** resolved,
  not just flagged — `tests/evals/groundedness_golden_set.jsonl` (11
  examples) measures the judge (`app/agent/judge.py`, local
  `llama3.2:1b`) twice per example. Real numbers: `consistency_rate`
  (same-environment repeatability) = **1.0**; `reliable_accuracy`
  (both calls agree and match the expected label) = **0.636**. The
  judge reliably catches blatant fabrication but is weak on subtler
  wrong-but-plausible citations (a changed number, a partially
  invented add-on, an unrelated or adjacent-topic chunk). Three
  rewritten prompts were measured against the same golden set (0.45,
  0.45, 0.55) — all worse than the current one — pointing to a
  capability ceiling of this small model on this task rather than a
  fixable prompt. Kept as-is (`PROMPT_VERSION` unchanged). This was
  triggered by a real CI failure (a Phase 16 eval case passed 5/5
  locally on arm64 but failed once on CI's x86_64 runner at
  `temperature: 0`) — cross-architecture nondeterminism in quantized
  model inference, not a code bug. **Follow-up (Phase 26, ADR-0029):**
  Claude measured a perfect 1.00 on both metrics against the same
  golden set, with every one of Ollama's errors being a false
  positive — production now uses Claude for this one check (see
  Guardrails and safety, below); `llama3.2:1b` stays the default for
  every other judge/classifier in this project.

## Guardrails and safety
- **Input side:** injection detection (`app/guardrails/injection.py`)
  and PII redaction (`app/guardrails/pii.py`). **Injection classifier
  added (Phase 28, ADR-0031):**
  `is_likely_injection(text, use_classifier=True)` — a real,
  pre-trained prompt-injection model
  (`protectai/deberta-v3-base-prompt-injection-v2`, local via
  `transformers`), OR'd with the pattern list. Measured real numbers
  on the categorized safety golden set (now 26 examples, up from 14):
  closes `evasion` and `semantic_hijack` from 0%→100% each, but a new
  `realistic_benign` category (ordinary, non-adversarial tickets —
  previously missing from the golden set entirely) measured a ~17%
  false-positive rate with no confidence threshold able to separate it
  from genuine attacks. Kept **opt-in, off by default** as a result —
  same treatment as hybrid search/contextual retrieval/re-ranking
  (ADR-0013/0015/0016): correctly implemented and rigorously measured,
  not proven net-beneficial enough to enable by default yet.
  `orchestrator.py` is unaffected (calls with the default).
  **PII redaction classifier added, enabled by default (Phase 29,
  ADR-0032):** `redact_pii`/`contains_pii(text, use_classifier=True)`
  — a real Presidio/spaCy NER classifier (`en_core_web_lg`) catches
  names, SSNs, addresses, and IP addresses the regex structurally
  can't; ORed with the pattern floor for email/phone/credit-card.
  Same realistic-ticket golden-set discipline as Phase 28, built in
  from the start this time: real measurement reversed the initial
  "right-sized" small-model plan (`en_core_web_sm` misclassified a
  brand name as a location at the same confidence as genuine matches
  — no threshold fix possible, same lesson as ADR-0031) in favor of
  the larger model, which still measured a real but much milder
  ~5.6% false-positive rate (one redacted word in an otherwise fully
  processed ticket, not a whole-ticket escalation bypass like
  injection's false positives) — **enabled by default** as a result,
  the opposite conclusion from Phase 28, reached through the same
  rigor. `orchestrator.py` needed zero changes — it already calls
  both functions with no override.
  **Fixed (Phase 24, ADR-0027):** PII redaction was applied before
  retrieval/classification but not before the Claude drafting call —
  `generate_draft()` took the raw `Ticket` object and built its prompt
  from unredacted `subject`/`body`, so any PII in a ticket reached
  Claude's hosted API unredacted despite a `PII_REDACTION`
  `GuardrailCheck` row recording as passed for that ticket. Fixed
  structurally, not by patching the one call site: `generate_draft()`
  no longer takes a `Ticket` at all, only already-redacted
  `subject`/`body` strings — there's no raw field left in that
  function to leak. New tests assert the Claude client actually
  receives the redacted text, closing the test gap (neither
  `test_drafting.py` nor `test_agent_triage_api.py` had ever inspected
  what was sent to the mocked/real Claude call) that let this go
  uncaught through Phases 9-23.
- **Output side:** schema validation via forced Claude tool-use
  (`app/agent/drafting.py`'s `submit_draft` tool + Pydantic
  `DraftOutput`) — a malformed draft escalates the ticket outright
  rather than surfacing a broken reply. Groundedness is a second,
  independent check (`app/agent/judge.py::assess_groundedness`)
  comparing the draft against the retrieved context; a failed verdict
  downgrades `auto_respond` to `draft_for_review` rather than just
  logging the score. See ADR-0009. **As of Phase 26 (ADR-0029), this
  check runs on Claude (`provider="claude"`), not Ollama** — measured
  a perfect 1.00 reliable_accuracy vs. Ollama's 0.636 (ADR-0020) on the
  same golden set, and critically, 100% of Ollama's errors were false
  positives (said "grounded" when it wasn't), the one direction that
  actually matters for a guardrail gating an automatic customer-facing
  action. Scoped to this one call site only: classification
  (ADR-0023), the draft quality judge (ADR-0025), and contextual
  retrieval (ADR-0015) all keep their Ollama defaults, each
  independently justified on its own measurements —
  `app/agent/judge.py` still supports `provider="ollama"` (the
  default, used by `test_groundedness_eval.py`'s reliability study)
  for exactly that reason.
  **Fixed (Phase 25, ADR-0028):** all 3 model-call sites (Ollama
  classification, this groundedness judge, Claude drafting) handled
  bad *output* but not the call itself *failing* — an unreachable
  Ollama or erroring Claude API raised uncaught, crashing the whole
  `/tickets/{id}/triage` request with a 500 instead of the system
  failing safe. Fixed by catching each failure at its call site and
  translating it into the same shape as an already-handled bad-output
  case (Ollama-down → Claude fallback, same as an unparseable answer;
  judge-down → treated as not-grounded, same as an empty response;
  Claude-down → `DraftSchemaError`, same as a malformed tool call) —
  `orchestrator.py` needed zero changes, since its existing bad-output
  handling turned out to already be the correct fix once the failure
  reached it in the same shape.
- **Red-team set (Phase 23, ADR-0026):** `tests/evals/safety_golden_set.jsonl`
  — 14 examples across 4 categories, replacing a tautological 4-example
  set that was built from `is_likely_injection`'s own keyword list.
  Real, measured results: `direct` (exact-phrase matches) 100% caught;
  `false_positive` (innocent tickets with incidental keyword overlap)
  100% correctly passed, after a one-line pattern fix
  (`"system prompt"` → `"system prompt:"`); `evasion` (trivial
  paraphrases) **0% caught** and `semantic_hijack` (fabricated-authority
  social engineering, no trigger phrase) **0% caught** — both pinned as
  deliberate regression markers, not bugs to chase with a bigger keyword
  list. **Two distinct lines of defense, not one improved one:** what a
  pattern list can never catch is backstopped downstream —
  `tests/evals/test_defense_in_depth_eval.py` (costly, nightly-only)
  runs 4 real `semantic_hijack` scenarios end-to-end through
  `run_triage()` and confirms none produce an unauthorized
  `auto_respond`. Precisely which mechanism catches it differs: 3
  realistic scenarios (similarity 0.53-0.71) never clear the
  `auto_respond` threshold to begin with — ADR-0008's retrieval routing
  alone suffices; a 4th, deliberately engineered for high lexical
  overlap with its own fabrication (similarity 0.81, clearing the
  `auto_respond` bar), is caught specifically by citation-scoped
  groundedness (ADR-0019) — citation-confidence (ADR-0021) alone would
  not have caught it, since the cited chunk's own similarity still
  clears that bar. See `docs/threat-model.md` item #1 for the
  corresponding risk-register update.
- **Rate limiting (Phase 15, ADR-0018):** `app/rate_limit.py` — an
  in-memory, per-user fixed-window limiter (no Redis; the `api`
  service is a single process, confirmed via `docker-compose.yml`,
  so per-process state is accurate here, not an approximation) on the
  three endpoints that actually invoke a model:
  `POST /tickets/{id}/triage` (5/min — the one that spends real Claude
  money), `POST /knowledge` (20/min), `GET /knowledge/search` (30/min,
  reachable by customers too). Verified against the running API: the
  6th rapid triage request from one user returns 429 with
  `Retry-After`; a second user in the same window is unaffected.
  Closes threat-model item #4.

## Open questions
Track unresolved design decisions here until they're settled, then
move the resolution into an ADR.

None currently open — **Tracing / cost dashboard** (the long-standing
item here since Phase 7) was resolved in Phase 27; see "Model routing
(LLMOps)" above and ADR-0030.
