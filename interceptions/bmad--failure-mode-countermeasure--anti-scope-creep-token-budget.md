# Interception: Anti-Scope-Creep Token Budget and Single-Goal Scoping

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Specifications growing beyond reliable LLM consumption capacity
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 27-30
- **Quote**:
> - **900-1600 tokens**: Optimal range for LLM consumption. Below 900 risks ambiguity; above 1600 risks context-rot in implementation agents.
> - **Neither limit is a gate.** Both are proposals with user override.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 19-23
- **Quote**:
> Token count check (see SCOPE STANDARD). If spec exceeds 1600 tokens:
>    - Show user the token count.
>    - HALT and ask human: `[S] Split -- carve off secondary goals` | `[K] Keep full spec -- accept the risks`
>    - On **S**: Propose the split -- name each secondary goal. Append deferred goals to `{deferred_work_file}`. Rewrite the current spec for the narrowed scope...

## The Interception

### Trigger
During spec creation (Step 2 of quick-dev), after the spec is drafted. The LLM measures the spec's token count against the 900-1600 token range.

### Redirect
If the spec exceeds 1600 tokens, the LLM must show the count, explain the context-rot risk, and present a split/keep decision to the human. On split, deferred goals are saved to a dedicated file and the spec is rewritten for the narrowed scope.

### Mechanism
A quantitative threshold (1600 tokens) provides an objective measurement rather than subjective judgment about spec complexity. The framework explicitly names the risk ("context-rot in implementation agents") to help the user make an informed decision. The "Neither limit is a gate" qualification prevents over-rigid application while maintaining the warning system.

## Failure Mode Analysis

### What Goes Wrong Without This
Over-large specs cause context-rot during implementation: the implementing agent loses track of earlier requirements as it works through later ones, producing implementations that satisfy some requirements while quietly dropping others. The failure is insidious because the output appears complete.

### How Common Is This Failure
Frequent. Users naturally request comprehensive features, and LLMs are inclined to produce verbose specifications. Without a quantitative check, specs commonly exceed the reliable consumption threshold.

### Model Specificity
All LLMs, though models with larger effective attention spans may tolerate somewhat higher token counts. The 1600-token threshold appears calibrated for current-generation models.

## Layering

### Layer Depth
First-order countermeasure working in concert with the multi-goal detection interception.

### Related Interceptions
- Multi-goal detection and split decision catches scope issues at the intent level
- Token count check catches scope issues at the spec level (after the multi-goal check has passed)
- Deferred work file provides a structural mechanism for capturing split-off goals
- JIT step loading reduces overall context pressure during implementation

### Guards Pattern
Guards the context management pattern at the specification level -- ensuring specs are sized for reliable LLM consumption.

### Based On Assumption
There is a quantitative relationship between spec size and implementation quality. The framework asserts that context-rot begins around 1600 tokens for implementation agents, based on empirical observation of when LLMs begin dropping requirements.

## Effectiveness

### Evidence of Effectiveness
The calibrated range (900-1600) with explicit risk naming ("below 900 risks ambiguity; above 1600 risks context-rot") suggests empirical tuning. The "Neither limit is a gate" qualification shows pragmatic design -- the framework respects user judgment while providing informed guidance.

### Potential Weaknesses
Token counting may not correlate perfectly with cognitive complexity. A 1000-token spec with dense cross-references may be harder to follow than a 2000-token spec with simple linear structure. The threshold is a proxy for complexity, not a direct measure.

### Comparable Approaches
Get-Shit-Done does not use explicit token budgets. Superpowers does not have quantitative spec size limits. BMAD's token budget approach is unique in providing a quantitative, measurable anti-scope-creep mechanism.
