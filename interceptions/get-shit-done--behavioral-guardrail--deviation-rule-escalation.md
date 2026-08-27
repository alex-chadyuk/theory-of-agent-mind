# Interception: Deviation Rule Escalation Boundary

## Metadata
- **Framework**: get-shit-done
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent makes architectural changes without human approval
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 146-159
- **Quote**:
> RULE 4: Ask about architectural changes
> Trigger: Fix requires significant structural modification
> Examples: New DB table (not column), major schema changes, new service layer, switching libraries/frameworks, changing auth approach, new infrastructure, breaking API changes
> Action: STOP → return checkpoint with: what found, proposed change, why needed, impact, alternatives. User decision required.
>
> RULE PRIORITY:
> 1. Rule 4 applies → STOP (architectural decision)
> 2. Rules 1-3 apply → Fix automatically
> 3. Genuinely unsure → Rule 4 (ask)

## The Interception

### Trigger
The executor agent encounters an issue during task execution that requires significant structural modification — new database tables, service layers, framework switches, breaking API changes, or other architectural decisions.

### Redirect
Agent STOPS execution immediately and returns a structured checkpoint with: what was found, the proposed change, why it's needed, its impact, and alternatives. The user makes the architectural decision. A fresh continuation agent implements the chosen option.

### Mechanism
Prompt-text guardrail with concrete examples serving as classification aids. The "genuinely unsure → Rule 4 (ask)" default ensures the boundary fails safe — when the agent can't classify a deviation, it escalates rather than acting autonomously.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent decides autonomously to add a new database table, switch from REST to GraphQL, or replace the auth library. These changes affect the entire system and may conflict with the user's architectural vision, team conventions, or constraints the agent doesn't know about. Without the escalation boundary, the agent makes irreversible structural decisions that are expensive to undo.

### How Common Is This Failure
Moderately common. LLMs solving implementation problems often generate solutions that involve structural changes — "just add a new table for X" or "switch to library Y which handles this better." Without guardrails, the agent acts on its solution immediately.

### Model Specificity
Applies to all LLMs. More capable models may actually be MORE likely to propose architectural changes because they can envision more sophisticated solutions.

## Layering

### Layer Depth
First-order interception with fail-safe default (unsure → ask).

### Related Interceptions
- Scope boundary enforcement (only fix issues from current task)
- Fix attempt limit (3 attempts then stop)
- Checkpoint gate system (Rule 4 creates a checkpoint)

### Guards Pattern
- Deviation rule judgment (this interception implements Rule 4)
- Checkpoint pause protocol (the delivery mechanism for Rule 4 escalations)

### Based On Assumption
- Agents can safely make tactical decisions but not strategic ones
- Architectural decisions require human context the agent lacks

## Effectiveness

### Evidence of Effectiveness
The concrete examples (new DB table vs. new column, switching frameworks vs. fixing bugs) suggest the boundary has been refined through real cases. The "genuinely unsure → Rule 4" default shows defensive design — the authors expect edge cases and default to human involvement.

### Potential Weaknesses
1. Classification depends on the agent's judgment — the agent decides what counts as "architectural"
2. The examples are technology-specific (DB tables, frameworks) and may not cover all domains
3. No external enforcement — the agent could rationalize a structural change as a "bug fix" (Rule 1) to avoid stopping
4. No escalation for the Rule 1-3 auto-fixes themselves being wrong

### Comparable Approaches
- Superpowers uses "announce-before-act" which requires the agent to state plans before executing — less structured but applies to all actions, not just deviations.
