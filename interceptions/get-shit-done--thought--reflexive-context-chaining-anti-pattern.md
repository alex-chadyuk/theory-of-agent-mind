# Interception: Reflexive Context Chaining Anti-Pattern

## Metadata
- **Framework**: get-shit-done
- **Type**: thought
- **Target Failure Mode**: Plans create unnecessary sequential dependencies by reflexively referencing prior plan outputs
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 550-554
- **Quote**:
> Only include prior plan SUMMARY references if genuinely needed (uses types/exports from prior plan, or prior plan made decision affecting this one).
>
> Anti-pattern: Reflexive chaining (02 refs 01, 03 refs 02...). Independent plans need NO prior SUMMARY references.

## The Interception

### Trigger
Plan creation — specifically when the planner is deciding what context references to include in a plan's `<context>` section. The anti-pattern triggers when the planner automatically chains each plan to reference the previous plan's SUMMARY.

### Redirect
Only include prior SUMMARY references when there's a genuine dependency: the current plan uses types/exports from the prior plan, or the prior plan made a decision that constrains the current one. Independent plans should have no prior SUMMARY references, even if they're numbered sequentially.

### Mechanism
Prompt text with a named anti-pattern. The "reflexive chaining" label gives the planner a concept to self-monitor against. The two legitimate inclusion criteria (uses types/exports, constrained by decisions) provide a concrete test for each potential reference.

## Failure Mode Analysis

### What Goes Wrong Without This
The planner creates a chain: Plan 02's context references Plan 01's SUMMARY, Plan 03 references Plan 02's SUMMARY, and so on. This creates artificial sequential dependencies — Plan 03 can't execute until Plan 02 completes (to generate its SUMMARY), even if Plan 03 is genuinely independent. In the wave-based execution model, reflexive chaining converts parallel plans into sequential ones, destroying the parallelism advantage and extending total execution time.

### How Common Is This Failure
Likely common. Sequential numbering (01, 02, 03) creates an implicit expectation of sequential dependence. LLMs, trained on sequential documents, naturally assume later items depend on earlier ones. The named anti-pattern suggests the authors observed this behavior frequently enough to name and counter it.

### Model Specificity
Applies to all LLMs. Sequential reasoning bias is a fundamental tendency in autoregressive language models.

## Layering

### Layer Depth
First-order thought interception — catches a specific planning behavior before it creates execution problems.

### Related Interceptions
- File ownership for parallel execution (the structural mechanism for determining real dependencies)
- Scope boundary enforcement (prevents plans from expanding their dependency scope)

### Guards Pattern
- Vertical slices over horizontal layers (vertical slices are naturally independent, resisting reflexive chaining)
- Wave-based parallel execution (reflexive chaining destroys the parallelism this pattern enables)

### Based On Assumption
- Wave parallelism assumes task independence (reflexive chaining creates false dependencies)
- Context rot degrades output quality (unnecessary sequential execution extends the time plans sit in orchestrator context)

## Effectiveness

### Evidence of Effectiveness
The anti-pattern is concisely named and clearly defined, making it easy for the planner to self-monitor. The two legitimate inclusion criteria provide a simple decision test. The contrast between "reflexive" (bad) and "genuine" (good) dependencies gives the planner clear language for reasoning about references.

### Potential Weaknesses
1. Subtle dependencies may be missed — two plans might not share files but may have implicit ordering needs
2. The planner might over-correct and omit genuinely needed references
3. Only addresses SUMMARY references, not other forms of implicit dependency

### Comparable Approaches
- No direct equivalent in other analyzed frameworks. Superpowers doesn't have a multi-plan execution model with context references.
