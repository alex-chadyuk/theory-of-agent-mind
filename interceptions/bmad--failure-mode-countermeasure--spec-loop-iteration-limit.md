# Interception: Spec Loop Iteration Limit (Max 5) as Infinite Loop Prevention

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Infinite spec-revision cycles between review and implementation
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 1-3
- **Quote**:
> ---
> specLoopIteration: 1
> ---

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 40
- **Quote**:
> Increment `{specLoopIteration}` on each loopback. If it exceeds 5, HALT and escalate to the human.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 36-43
- **Quote**:
> 3. Process findings in cascading order. If intent_gap or bad_spec findings exist, they trigger a loopback -- lower findings are moot since code will be re-derived. If neither exists, process patch and defer normally. Increment `{specLoopIteration}` on each loopback. If it exceeds 5, HALT and escalate to the human.
>    - **intent_gap** -- Root cause is inside `<frozen-after-approval>`. Revert code changes. Loop back to the human to resolve.
>    - **bad_spec** -- Root cause is outside `<frozen-after-approval>`. Before reverting code: extract KEEP instructions...

## The Interception

### Trigger
During the review step (step-04) of quick-dev, when findings classified as `intent_gap` or `bad_spec` would trigger a loopback to spec revision and re-implementation.

### Redirect
Each loopback increments a counter initialized at 1. When it exceeds 5, the LLM must HALT and escalate rather than continuing the loop. This prevents the review-revise-review cycle from running indefinitely.

### Mechanism
A frontmatter variable (`specLoopIteration`) provides persistent state across loopbacks. The cascading classification (intent_gap > bad_spec > patch > defer > reject) ensures that the most serious findings are addressed first, and that lower-priority findings are discarded during loopbacks ("lower findings are moot since code will be re-derived").

## Failure Mode Analysis

### What Goes Wrong Without This
The review step finds spec issues, which trigger re-implementation, which introduces new issues during review, which trigger another re-implementation -- creating an infinite loop. Each iteration consumes full context of spec revision + implementation + review, and the accumulated changes may make the spec internally inconsistent.

### How Common Is This Failure
Moderate. Spec-review loops are a known pattern in automated code generation workflows. The risk increases when the review is adversarial (finding issues is its job) and the spec is complex.

### Model Specificity
All LLMs. The loop arises from the workflow architecture rather than model-specific behavior.

## Layering

### Layer Depth
First-order countermeasure with structural reinforcement (frontmatter counter provides persistent state that survives JIT step loading).

### Related Interceptions
- Frozen-after-approval content lock prevents spec modifications in the wrong section during loopbacks
- Spec Change Log tracks what was changed across iterations, preventing circular revisions
- KEEP instructions preserve positive aspects of code during reverts, preventing regression
- Three-consecutive-failure circuit breaker provides similar protection in the implementation step

### Guards Pattern
Guards the review integrity pattern -- ensuring the review-revise cycle terminates and does not consume unbounded resources.

### Based On Assumption
Without an explicit iteration limit, the spec-review-revise cycle can run indefinitely. The limit of 5 represents a judgment that if 5 revision cycles haven't resolved the issues, the problem requires human creative intervention rather than more LLM iteration.

## Effectiveness

### Evidence of Effectiveness
The cascading classification system is sophisticated -- by discarding lower-priority findings during loopbacks, it prevents finding accumulation across iterations. The KEEP instruction mechanism during bad_spec reverts prevents regression, ensuring each iteration makes net progress.

### Potential Weaknesses
Five iterations may be too many for some workflows (wasting resources on oscillating revisions) or too few for genuinely complex specs. The counter persists in frontmatter but could be reset if the file is regenerated from scratch during a loopback.

### Comparable Approaches
Get-Shit-Done uses fix-attempt limits with similar numeric thresholds. Superpowers does not have explicit iteration limits. The cascading classification with KEEP instructions is architecturally unique to BMAD.
