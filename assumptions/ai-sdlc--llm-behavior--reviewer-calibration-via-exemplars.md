# Assumption: Reviewer Behaviour Is Tunable via Exemplar Calibration Corpus

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/review-policy.md`
- **Lines**: 22-28
- **Quote**:
> ## Review Exemplars
>
> Read `.ai-sdlc/review-exemplars.yaml` for 20 labeled examples showing:
> - **True positives** — real bugs you should catch (null pointers, injection, off-by-one)
> - **False positives** — issues you should NOT flag (trusted config, bounded regex, sequential awaits)
> - **Borderline cases** — judgment calls with correct disposition (approve with suggestion)
>
> When you encounter a pattern similar to an exemplar, follow the exemplar's verdict.

### Supporting Evidence
- **File**: framework report — `review-policy.md`, `review-principles.md`, `review-exemplars.yaml` named together as the "review calibration corpus."
- **File**: framework report — `cli-sa-calibrate`, `cli-sa-feedback`, `dor-corpus`, `orchestrator-corpus`, `deps-corpus`, `tui-corpus` aggregators feed corpus-rigorous promotion.

## The Assumption

The framework assumes reviewer LLM behaviour is **tunable in production** by a curated exemplar corpus — a labelled set of true-positive / false-positive / borderline findings — without retraining or fine-tuning. The exemplars are loaded as context (via `review-policy.md` referenced by autoContext skill + the `get_review_policy` MCP tool) and the LLM is instructed to "follow the exemplar's verdict" when patterns match. The framework treats exemplar pattern-matching as a reliable in-context steering mechanism for reviewer calibration.

## Why This Is an Assumption

The alternative is per-model fine-tuning (the framework explicitly avoids) or static prompt rules without examples. AI-SDLC bets that 20 labelled examples can produce more reliable calibration than 20 abstract rules — and that the calibration corpus can grow over time as the operator notices systematic miscalibrations. The aggregators (`cli-sa-feedback`, `cli-sa-calibrate`, the various `*-corpus` bins) are the framework's commitment to corpus-rigorous calibration — they encode "we will accumulate labelled data and promote features only when the corpus supports them" (this is the "hybrid promotion model" in `docs/operations/dor-promotion.md`).

## Implications

- A single `review-exemplars.yaml` file is part of the reviewer's input on every dispatch.
- The framework's "Golden Rule" ("When in doubt, approve with a suggestion") is calibrated against exemplars showing what `approve-with-suggestion` looks like.
- A corpus-promotion loop exists: features sit in `experimental` until corpus or spot-check evidence supports default-on.
- `review-policy.md` is treated as a *living document* — operators can update it with better calibration rules when false-positive patterns recur.
- The framework's `cli-sa-feedback` flow lets operators add labelled cases to the exemplar bank without writing new prompts.

## Dependencies and Conflicts

### Depends On
- LLMs being able to pattern-match exemplars to new findings effectively (an in-context-learning capability claim).
- The exemplar corpus being curated honestly (no biased labelling).
- The operator's calibration discipline (the loop only works if `cli-sa-feedback` is used).

### Conflicts With
- Frameworks that use rule-based reviewer guidance without exemplars.
- Static-fine-tuning frameworks that pre-tune reviewer models offline.

### Related Patterns
- Exemplar-based-calibration pattern (named in `review-policy.md`).
- Corpus-rigorous-promotion pattern (features move from experimental → default-on based on accumulated evidence).
- Living-policy-document pattern (`.ai-sdlc/review-policy.md` is editable per-project).

### Related Interceptions
- The exemplar bank is a kind of failure-mode-countermeasure: each false-positive added to the corpus is a future interception against that pattern recurring.

### Theory Linkage
Linked to the **compliance theory** — the framework engineers compliance via exemplars rather than rules alone, betting that LLMs respond more reliably to concrete cases than to abstract policy. Linked to the **quality theory** — quality is process-correct (followed the corpus) with the corpus itself being the operator-tuned ground truth.
