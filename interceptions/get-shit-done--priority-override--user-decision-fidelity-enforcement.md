# Interception: User Decision Fidelity Enforcement

## Metadata
- **Framework**: get-shit-done
- **Type**: priority-override
- **Target Failure Mode**: Agent overrides explicit user decisions with its own judgment
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 53-82
- **Quote**:
> CRITICAL: User Decision Fidelity
>
> 1. Locked Decisions (from `## Decisions`) — MUST be implemented exactly as specified
>    - If user said "use library X" → task MUST use library X, not an alternative
>    - If user said "card layout" → task MUST implement cards, not tables
>    - If user said "no animations" → task MUST NOT include animations
>    - Reference the decision ID (D-01, D-02, etc.) in task actions for traceability
>
> 2. Deferred Ideas (from `## Deferred Ideas`) — MUST NOT appear in plans
>    - If user deferred "search functionality" → NO search tasks allowed
>    - If user deferred "dark mode" → NO dark mode tasks allowed
>
> 3. Claude's Discretion (from `## Claude's Discretion`) — Use your judgment
>
> If conflict exists (e.g., research suggests library Y but user locked library X):
> - Honor the user's locked decision
> - Note in task action: "Using X per user decision (research suggested Y)"

## The Interception

### Trigger
Every plan creation. The planner must verify decision fidelity before returning any plan:
- Every locked decision has a task implementing it
- Task actions reference the decision ID (D-01, D-02, etc.)
- No task implements a deferred idea
- Discretion areas are handled reasonably

### Redirect
Locked decisions override all other considerations — including the planner's own research findings. If research suggests a better alternative, the planner must still use the user's locked choice and merely note the discrepancy. Deferred ideas are actively suppressed — they cannot appear even as optional or future-work items.

### Mechanism
Prompt text with a three-tier decision classification (Locked, Deferred, Discretion) and a self-check checklist. Decision IDs provide traceability. The conflict resolution rule (honor user, note research) is the strongest priority override in the framework — user decisions override even technically superior alternatives.

## Failure Mode Analysis

### What Goes Wrong Without This
The planner substitutes its judgment for the user's explicit decisions. Common scenarios: research finds a "better" library and the planner uses it instead of the user's choice; the planner adds deferred features because they seem natural extensions; the planner reinterprets the user's design choice ("cards") as a different but "equivalent" implementation ("tiles" or "tables"). This creates a trust violation — the user expects their decisions to be final, not advisory.

### How Common Is This Failure
Common. LLMs are trained to be helpful, which often manifests as overriding user preferences with "better" alternatives. The specific examples (library substitution, layout change, feature addition) suggest these failures were observed in practice.

### Model Specificity
Applies to all LLMs but likely more pronounced in more capable models that have stronger opinions about "better" approaches.

## Layering

### Layer Depth
First-order priority override — directly prevents decision substitution with no meta-interception needed.

### Related Interceptions
- CLAUDE.md takes precedence over plans (project conventions also override planner judgment)
- Artifact pipeline precedence (upstream artifacts constrain downstream — user decisions are the ultimate upstream)
- Scope boundary enforcement (prevents feature creep that might introduce deferred ideas)

### Guards Pattern
- Dream extraction questioning (the phase where user decisions are captured)
- Plan-check-replan loop (checker may verify decision fidelity)

### Based On Assumption
- Users dream, not specify (the discuss phase produces decisions in Locked/Deferred/Discretion format)
- Solo developer with agent partnership (the user is the sole decision authority)

## Effectiveness

### Evidence of Effectiveness
The three-tier classification (Locked/Deferred/Discretion) is well-designed — it doesn't prevent all agent judgment, only constrains it where the user has spoken. The decision ID traceability requirement (referencing D-01, D-02) enables verification. The conflict resolution rule ("honor user, note research") preserves the research finding for future reconsideration without violating the current decision.

### Potential Weaknesses
1. Depends on the discuss phase correctly classifying decisions into the three tiers
2. Users might make technically poor decisions that the planner should push back on
3. Decision IDs must be maintained across plan revisions
4. "Discretion" areas are undefined — the boundary between discretion and locked is judgment-dependent

### Comparable Approaches
- Superpowers' three-tier instruction hierarchy (User > Skills > System) is a similar priority override but operates at the instruction level, not the decision level. GSD's approach is more granular — individual decisions within a conversation are classified and enforced.
