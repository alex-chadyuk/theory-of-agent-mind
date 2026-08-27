# Interception: Anti-Enterprise Pattern Detection

## Metadata
- **Framework**: get-shit-done
- **Type**: thought
- **Target Failure Mode**: Agent introduces organizational complexity unsuited to solo developer context
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 116-121
- **Quote**:
> Anti-enterprise patterns (delete if seen):
> - Team structures, RACI matrices, stakeholder management
> - Sprint ceremonies, change management processes
> - Human dev time estimates (hours, days, weeks)
> - Documentation for documentation's sake

## The Interception

### Trigger
Detection of enterprise/team-oriented constructs in plan output: team structures, RACI matrices, stakeholder management, sprint ceremonies, change management processes, human dev time estimates, unnecessary documentation.

### Redirect
Delete the enterprise patterns. The framework explicitly says "delete if seen" — not "reconsider" or "simplify," but remove entirely. Plans should reflect the solo developer + Claude model: one person, one AI implementer, no coordination overhead.

### Mechanism
Prompt text with a concrete deletion list. The imperative "delete if seen" is stronger than most thought interceptions, which redirect rather than delete. This operates as a pattern-matching filter on the planner's own output.

## Failure Mode Analysis

### What Goes Wrong Without This
The LLM, trained extensively on corporate software development content, defaults to enterprise patterns: creating team roles, adding sprint structures, estimating in human-days, writing process documentation. These patterns are counterproductive for a solo developer + AI workflow — they add overhead, consume context, and produce artifacts nobody needs. The planner might create a "Team Lead reviews architecture" checkpoint when there's only one human, or estimate "2 sprint points" when the executor is an AI.

### How Common Is This Failure
Common. LLMs are trained on vast amounts of corporate software development documentation. Enterprise patterns are deeply embedded in their default output distribution. The explicit deletion list suggests the authors observed this frequently enough to enumerate specific anti-patterns.

### Model Specificity
Applies to all LLMs trained on general software development content. Enterprise patterns are so prevalent in training data that all major models exhibit this tendency. More capable models may self-correct but still benefit from the explicit filter.

## Layering

### Layer Depth
First-order thought interception — directly catches and removes specific output patterns.

### Related Interceptions
- Specificity self-test (prevents vague enterprise-style tasks)
- Scope boundary enforcement (prevents scope expansion into organizational concerns)

### Guards Pattern
- Thin orchestrator delegation (the solo developer model this interception protects)
- Context budget estimation (enterprise artifacts waste context budget)

### Based On Assumption
- Solo developer with agent partnership (the fundamental user model)
- Plans are sufficient prompts (enterprise overhead adds noise to prompts)

## Effectiveness

### Evidence of Effectiveness
The specificity of the list (RACI matrices, sprint ceremonies, change management) suggests these exact patterns were observed in planner output. The "delete if seen" imperative is unusually strong for a thought interception, implying the authors found softer redirects insufficient.

### Potential Weaknesses
1. Users working in team contexts might legitimately need some coordination artifacts
2. The list is fixed — novel enterprise patterns not in the list will pass through
3. "Documentation for documentation's sake" is subjective — useful documentation might be caught

### Comparable Approaches
- Superpowers doesn't explicitly filter enterprise patterns but its skill-based architecture implicitly limits scope to technical tasks.
