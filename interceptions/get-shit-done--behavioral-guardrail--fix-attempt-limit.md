# Interception: Fix Attempt Limit

## Metadata
- **Framework**: get-shit-done
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent enters infinite fix-retry loops
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 178-181
- **Quote**:
> FIX ATTEMPT LIMIT:
> Track auto-fix attempts per task. After 3 auto-fix attempts on a single task:
> - STOP fixing — document remaining issues in SUMMARY.md under "Deferred Issues"
> - Continue to the next task (or return checkpoint if blocked)
> - Do NOT restart the build to find more issues

## The Interception

### Trigger
3 auto-fix attempts on a single task have been made without resolving the issue.

### Redirect
Agent STOPS fixing the current issue, documents remaining issues in SUMMARY.md under "Deferred Issues," and either continues to the next task or returns a checkpoint if blocked. Explicit prohibition: "Do NOT restart the build to find more issues."

### Mechanism
Prompt-text guardrail requiring the agent to self-track fix attempts as a counter. No external enforcement — the agent must count its own attempts.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent encounters a test failure, fixes one thing, runs tests, finds another failure, fixes that, runs again — entering a debugging loop that consumes the entire context window. Each fix attempt seems productive ("I'm making progress") but the cumulative cost exceeds the value. Without a hard limit, the agent can spend 80% of its context on a single stubborn issue.

### How Common Is This Failure
Common. LLMs are persistent problem-solvers and will iterate on a failing test or build indefinitely if not stopped. The "Do NOT restart the build to find more issues" clause suggests a specific observed pattern where agents re-run builds hoping for different results or discovering more issues to fix.

### Model Specificity
Applies to all LLMs. May be especially common in capable models that believe they can solve any problem with enough attempts.

## Layering

### Layer Depth
First-order interception with an anti-evasion clause ("Do NOT restart the build").

### Related Interceptions
- Scope boundary enforcement (prevents fixing unrelated issues)
- Deviation rule escalation (Rule 4 can preempt fix attempts for architectural issues)
- Node repair budget (`workflow.node_repair_budget: 2` — separate attempt limit for the auto-repair system)

### Guards Pattern
- Deviation rule judgment (limits how many times auto-fix rules apply)
- Atomic commit per task (partial progress is committed before stopping)

### Based On Assumption
- 3 attempts is sufficient to determine if a fix is achievable by the agent
- Documenting unfixed issues is better than consuming unlimited context

## Effectiveness

### Evidence of Effectiveness
The specific 3-attempt limit and the companion "Do NOT restart the build" clause suggest empirical refinement. The separate `node_repair_budget: 2` in config.json shows the framework uses attempt limits consistently across subsystems.

### Potential Weaknesses
1. Self-tracking: The agent must count its own attempts, which is unreliable
2. 3 may be too few for genuinely complex issues, or too many for simple ones
3. No distinction between "making progress" (each attempt gets closer) and "stuck" (same error repeating)

### Comparable Approaches
- Superpowers uses "delete and restart" after violations — a more aggressive approach that discards work rather than documenting partial progress.
