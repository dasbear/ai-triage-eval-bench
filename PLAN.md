# Spec — AI Triage Eval Bench

**Status:** Specced Dec 23, 2026. Not started. Lower priority — post-leave project
(see `positioning-plan.md`). Build sessions are sized at 60–90 minutes each.
**Owner:** Dylan (dataset labeler / evaluator). Build help via his usual agent
workflow is fine for the harness; the ground-truth labels, the severity
rubric, and the failure-mode verdicts must be his judgment — the dataset *is*
his triage expertise, and the repo's value collapses if the labels aren't his.

## 1. Purpose

The Dec 22 best-fit role (Dropzone Detection Engineering Lead) is, at its
core, about the *quality* of an AI detection/triage agent: does it verdict
alerts the way a good analyst would, where does it fail, and how do you know.
AI Triage Eval Bench builds the harness that answers those questions:
(1) a labeled dataset of 60–100 synthetic SOC alerts with ground-truth
verdicts, severities, and rationales — generated for breadth, then
hand-corrected and labeled by Dylan; (2) a triage agent (frontier model via
API, behind a versioned prompt) that verdicts each alert with structured
reasoning; (3) a scoring harness measuring accuracy, severity calibration,
and failure modes, with a prompt v1 → v2 comparison. Evals appear in only
3/30 broad-scan postings by name, but they are central to the best-fit
Dec 22 roles (Dropzone; Coinbase detection platform), and the methodology —
labeled data, calibration, failure taxonomy — is the detection-quality
vocabulary those teams hire for. Python 12/30; detection craft throughout.

**Non-goals:** Not a SOC product, not an auto-triage system for any real
alert stream, and never run against Rubrik alerts or any employer data —
the dataset is synthetic, written from public TTP knowledge. Not a model
benchmark for its own sake: a single agent configuration evaluated deeply
beats five models evaluated shallowly, and cross-model comparison is an
explicit stretch item, not v1. The bench does not fine-tune anything, and
its scores are claims about *this dataset, this prompt, this model version*
— the report says so, prominently.

## 2. Deliverables (definition of done)

1. The dataset (`dataset/`): 60–100 synthetic alerts in a documented JSON
   schema — alert source/type (EDR, IdP, cloud, email, proxy/DNS, endpoint
   auth), the fields a triage analyst would actually see, and ground truth:
   `verdict (true_positive | false_positive | benign_positive)`,
   `severity (critical | high | medium | low)`, `rationale` (2–4 sentences
   in Dylan's words), and `key_signals` (the fields that should drive the
   verdict). Every label hand-reviewed by Dylan; the generation-vs-correction
   history is preserved in git (the diff *is* evidence of judgment).
2. A severity/verdict rubric (`docs/rubric.md`) written *before* labeling
   begins: what makes something a benign positive vs. false positive, how
   severity is assigned (blast radius, evidence strength, asset criticality),
   and worked examples. The agent's prompt may not contain rubric content
   that isn't in this doc — the doc is the source of truth.
3. The triage agent runner (`bench/agent.py`): takes one alert, returns a
   schema-validated structured verdict (verdict, severity, confidence,
   rationale, key signals cited), with model id, prompt version, and
   parameters recorded per run. Invalid/unparseable output is a scored
   outcome (`invalid_output`), never retried silently into a pass.
4. The scoring harness (`bench/score.py`): verdict accuracy (full confusion
   matrix), per-class precision/recall, severity calibration (exact match,
   off-by-one rate, and a weighted score penalizing under-triage of
   criticals more than over-triage), confidence calibration (stated
   confidence vs. empirical accuracy per bucket), and per-alert-class
   breakdowns.
5. The evaluation report (`docs/evaluation.md`): headline metrics for
   prompt v1; a failure-mode taxonomy with concrete examples grouped by
   root cause (missing context, over-weighting a scary field, under-
   weighting identity signals, severity anchoring, hallucinated context —
   whatever the data actually shows); prompt v2 changes, each tied to a
   failure class; v1 vs. v2 metrics; and a closing section, "what a human
   still has to own," derived from the residual failures.
6. Reproducibility: a run is fully described by dataset version (git SHA),
   prompt version, model id, and parameters — all stamped into the results
   file. Raw agent outputs for every scored run are committed (synthetic
   data only) so any number in the report can be traced to a transcript.
7. A README a hiring manager can understand in 3 minutes: what this
   measures, headline results, and the failure taxonomy in plain language.

## 3. Repo layout

```
ai-triage-eval-bench/
├── README.md
├── PLAN.md                  # this spec
├── docs/
│   ├── rubric.md            # verdict + severity rubric (written first)
│   ├── dataset-design.md    # alert-class plan, balance targets, generation method
│   └── evaluation.md        # the report (deliverable 5)
├── dataset/
│   ├── alerts/              # one JSON file per alert: a001.json …
│   ├── labels/              # ground truth per alert id (kept separate from agent inputs!)
│   └── MANIFEST.json        # dataset version, counts by class/verdict/severity
├── bench/
│   ├── agent.py             # triage agent runner (API, structured output)
│   ├── prompts/
│   │   ├── v1.md            # versioned prompts; v2+ added, never edited in place
│   │   └── v2.md
│   ├── score.py             # confusion matrix, calibration, breakdowns
│   ├── taxonomy.py          # failure-mode tagging helpers
│   └── run.py               # orchestrates a full scored run, stamps provenance
├── results/                 # per-run: raw outputs + scores (JSON), dated + versioned
├── tests/
│   ├── test_dataset.py      # schema, label completeness, leakage checks
│   ├── test_score.py        # scorer correctness on hand-computed fixtures
│   └── test_agent.py        # output-schema handling, invalid-output path (mocked API)
├── .gitlab-ci.yml           # pytest only — CI makes no model API calls
└── requirements.txt         # pinned: pydantic, pytest, model SDK(s) used
```

**Leakage rule (structural, not procedural):** the agent runner reads only
`dataset/alerts/`; labels live in `dataset/labels/` and are imported only by
the scorer. A CI test asserts the agent module has no import path to labels,
and alert files are schema-checked to contain no ground-truth fields — the
bench's credibility depends on this separation being mechanical.

## 4. Dataset design (the heart of the project)

- **Class balance (targets, finalized in dataset-design.md):** endpoint/EDR
  ~25%, identity/IdP ~25%, cloud ~20%, email/phishing ~15%, network/proxy
  ~15%. Verdict balance: roughly 40% false positive, 30% benign positive,
  30% true positive — triage reality is FP-heavy, and a TP-heavy dataset
  would flatter the agent.
- **Difficulty tiers:** each alert is tagged `clear | judgment | adversarial`
  at labeling time. *Clear* = a competent analyst verdicts in a minute.
  *Judgment* = requires weighing conflicting signals. *Adversarial* =
  designed to bait a specific failure: the benign admin tool with a scary
  name, the true positive that looks like a software update, the alert with
  one field that screams "critical" and five that say "scanner noise,"
  the alert whose correct verdict is "insufficient evidence — escalate"
  (the rubric must define how that maps to labels, or these cases are
  unfair — decided in the rubric, in advance).
- **Generation method:** alerts drafted with LLM help for breadth and
  surface realism, then every one read, corrected, and labeled by Dylan.
  Fields an analyst would see are included; fields no real source emits are
  removed — realism of *shape* matters more than volume.
- **No employer data:** no alert is a retelling of a specific Rubrik
  incident. Archetypes from public reporting only. If an archetype only
  exists because Dylan saw it at work, it doesn't go in (same rule as the
  Detection-as-Code Lab).

## 5. Testing & CI

Per Dylan's coding rule: breakage modes in the brief and tests up front;
green CI is not verification — the scorer gets hand-checked against
hand-computed fixtures, and Dylan reads raw transcripts behind the numbers.

- **Scorer correctness:** a fixture set of ~10 (label, agent output) pairs
  with hand-computed confusion/calibration expectations; the scorer must
  reproduce them exactly, including the weighted severity score and the
  confidence buckets. Calibration math is where silent bugs live — this
  test set is written before the scorer.
- **Dataset tests:** schema validity; every alert has exactly one label;
  label rationale non-empty; `key_signals` reference fields that exist in
  the alert; balance report regenerates MANIFEST.json and CI diffs it
  (drift check); no alert file contains the words of its own rationale
  (crude leakage tripwire, plus the structural separation in §3).
- **Agent tests (mocked API):** malformed JSON → `invalid_output` scored,
  not crashed; model returns a severity outside the enum → invalid;
  API timeout → run records the alert as `error`, continues, and the run
  is flagged incomplete (an incomplete run's headline metrics are marked
  provisional in the report generator).
- **Prompt-version discipline test:** prompts are immutable once a run
  references them — CI checks that files under `bench/prompts/` referenced
  by any committed results file are unchanged since that run (hash in the
  results provenance vs. current file hash; intentional changes require a
  new version file).

**Edge cases designed in up front:**
- The agent cites a "key signal" field that doesn't exist in the alert
  (hallucinated context) — scorer detects and tags it; this is a first-
  class failure mode, not a parse error
- Confidence calibration with tiny buckets (a bucket with 2 samples must
  not be reported as "100% accurate at 0.9 confidence" without the n) —
  report prints bucket sizes and suppresses calibration claims under a
  minimum n
- Dataset edits after a run: results are tied to the dataset git SHA;
  re-scoring old outputs against new labels is possible but the report
  must label it as a re-score, never mix it into the original run's numbers
- Class imbalance in *results*: if the agent calls everything false
  positive it gets ~40% "accuracy" for free — headline reporting leads with
  per-class recall (esp. true-positive recall and critical under-triage),
  not raw accuracy, and the scorer's summary enforces that ordering
- Identical alerts with different labels (data error or genuine rubric
  ambiguity) — dataset test flags near-duplicate alerts; Dylan adjudicates;
  adjudications are appended to the rubric as examples
- Model version drift mid-project: model id is part of provenance; a v2
  prompt evaluated on a newer model is a *different run*, reported
  separately — v1-vs-v2 comparisons must hold the model constant, and the
  run tooling refuses to label a comparison otherwise

## 6. Build phases (≈5 sessions)

- **Phase 0 — Rubric & dataset design (1 session):** rubric.md and
  dataset-design.md written and committed before any alert exists.
  *Exit:* Dylan can label three sample alerts using only the rubric,
  without improvising new rules — gaps found get written into the rubric,
  not held in his head.
- **Phase 1 — Dataset v1 (1–2 sessions):** 60 alerts minimum (target 80)
  generated, corrected, labeled; dataset tests green; MANIFEST published.
  *Exit:* balance targets met or deviations documented; Dylan has read
  every label once more in a dedicated pass (labeling fatigue is the top
  data-quality risk — the second read is the control).
- **Phase 2 — Runner + scorer (1 session):** agent runner with structured
  output, scorer with hand-computed fixture tests, mocked-API tests.
  *Exit:* scorer reproduces fixture expectations exactly; a 5-alert smoke
  run completes with full provenance stamping.
- **Phase 3 — Run v1 + failure taxonomy (1 session):** full run on prompt
  v1; Dylan reads at least 15 raw transcripts (all critical misses plus a
  random sample); failure taxonomy drafted from what he actually sees.
  *Exit:* evaluation.md v1 section complete with per-class metrics; every
  critical under-triage has a named root cause or an explicit "unexplained."
- **Phase 4 — Prompt v2 + comparison (1 session):** v2 changes each tied to
  a failure class; full re-run on the same model; comparison written,
  including anything that got *worse*. *Exit:* report closes with the
  "what a human still has to own" section, grounded in residual failures —
  that section is the interview artifact.

## 7. Risks & constraints

- **Label quality is the whole game.** A bench with sloppy labels measures
  nothing. The rubric-first order, the second labeling pass, and the
  near-duplicate adjudication are the mitigations; if time gets tight, cut
  dataset size, never label review.
- **Overfitting the prompt to the dataset** is expected and must be named:
  v2's gains are on *this* dataset. The report frames v2 as evidence of an
  evaluation *method*, not of a generally better prompt — that framing is
  what a Dropzone-quality reviewer wants to see.
- **API cost/drift:** full runs cost real money and models change under
  fixed ids rarely but parameters/providers shift; runs are batched,
  budgeted in the run config, and provenance-stamped so drift is visible.
- **No employer data** (§4) — synthetic archetypes only.
- **Scope creep:** no second model in v1, no fine-tuning, no UI, no live
  alert ingestion. The dataset + method are the deliverable.

## 8. What this buys, mapped back to the research

- Evals 3/30 by name — but the Dec 22 report's #1 best-fit role (Dropzone
  Detection Engineering Lead, $200–250k) is a detection-*quality* job, and
  this bench is that job in miniature: dataset, rubric, calibration,
  failure taxonomy, iteration.
- Detection quality/lifecycle vocabulary for the Coinbase detection-
  platform lane; Python 12/30 evidenced through the harness.
- Shares methodology with Log Secrets Hunter (per-layer precision/recall)
  — the calibrated plan says pick one as the primary Python proof; this
  one is the pick if the detection/AI-SOC lane stays the target, Hunter if
  the security-engineering lane does.
- Brag-doc line on completion: "Built an AI SOC triage evaluation bench:
  an 80-alert hand-labeled dataset with a published severity rubric, a
  structured-output triage agent, and a scoring harness (per-class recall,
  severity and confidence calibration); documented the failure taxonomy
  and the prompt iteration it drove."
