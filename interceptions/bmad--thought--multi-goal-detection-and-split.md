# Interception: Multi-Goal Detection and Forced Split Decision

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: thought
- **Target Failure Mode**: LLM accepting unbounded scope without questioning it
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 26-29
- **Quote**:
> - **Single goal**: One cohesive feature, even if it spans multiple layers/files. Multi-goal means >=2 **top-level independent shippable deliverables** -- each could be reviewed, tested, and merged as a separate PR without breaking the others. Never count surface verbs, "and" conjunctions, or noun phrases. Never split cross-layer implementation details inside one user goal.
>   - Split: "add dark mode toggle AND refactor auth to JWT AND build admin dashboard"
>   - Don't split: "add validation and display errors" / "support drag-and-drop AND paste AND retry"

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md
- **Lines**: 47-52
- **Quote**:
> Multi-goal check (see SCOPE STANDARD). If the intent fails the single-goal criteria:
>    - Present detected distinct goals as a bullet list.
>    - Explain briefly (2-4 sentences): why each goal qualifies as independently shippable, any coupling risks if split, and which goal you recommend tackling first.
>    - HALT and ask human: `[S] Split -- pick first goal, defer the rest` | `[K] Keep all goals -- accept the risks`
>    - On **S**: Append deferred goals to `{deferred_work_file}`. Narrow scope to the first-mentioned goal. Continue routing.

## The Interception

### Trigger
During Step 1 of quick-dev, after intent clarification. The LLM evaluates whether the user's request contains multiple independently shippable deliverables.

### Redirect
Instead of accepting a multi-goal request and attempting to implement everything at once, the LLM must present detected goals, explain the split rationale, and HALT for human decision. The user explicitly chooses [S]plit or [K]eep.

### Mechanism
A precise definition of "multi-goal" is provided with both positive and negative examples, preventing the LLM from over-splitting or under-splitting. The definition specifically addresses LLM surface-parsing tendencies: "Never count surface verbs, 'and' conjunctions, or noun phrases." The HALT forces human decision rather than allowing the LLM to make the scoping call autonomously.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs will accept any scope the user provides and attempt to implement it in a single pass. Large multi-goal requests exhaust context windows, produce lower-quality implementations, and create monolithic changesets that are difficult to review, test, or roll back.

### How Common Is This Failure
Frequent. Users naturally bundle related work, and LLMs are sycophantic -- they accept scope without pushback.

### Model Specificity
All LLMs. Sycophantic scope acceptance is a universal tendency.

## Layering

### Layer Depth
First-order interception with a structural reinforcement (the deferred_work_file captures split-off goals for future work).

### Related Interceptions
- Token count check in Step 2 catches specs that are too large even after passing the single-goal check
- 900-1600 token scope standard provides a quantitative guardrail
- Deferred work file prevents goals from being lost when split off

### Guards Pattern
Guards the scope-control pattern -- ensuring each implementation unit is small enough for reliable LLM execution.

### Based On Assumption
LLMs produce higher-quality implementations on focused, bounded tasks. The framework assumes that context-rot sets in above ~1600 tokens of spec, making single-goal scoping critical for implementation quality.

## Effectiveness

### Evidence of Effectiveness
The carefully calibrated split/don't-split examples suggest empirical tuning. The "Never count surface verbs" instruction specifically addresses observed LLM over-splitting behavior. The human decision gate prevents both over-splitting and under-splitting.

### Potential Weaknesses
An LLM might misclassify truly independent goals as "cross-layer implementation details" of a single goal. The definition of "independently shippable" requires judgment that LLMs may not apply consistently.

### Comparable Approaches
Get-Shit-Done uses scope boundary enforcement with deviation rules. Superpowers does not have an explicit multi-goal detection mechanism. BMAD's approach is distinctive in providing concrete split/don't-split examples that address LLM surface-parsing biases.
