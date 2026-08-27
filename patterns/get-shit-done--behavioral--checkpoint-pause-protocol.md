# Pattern: Checkpoint Pause Protocol

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/checkpoints.md
- **Lines**: 272-282
- **Quote**:
> When Claude encounters `type="checkpoint:*"`:
> 1. Stop immediately - do not proceed to next task
> 2. Display checkpoint clearly using the format below
> 3. Wait for user response - do not hallucinate completion
> 4. Verify if possible - check files, run tests, whatever is specified
> 5. Resume execution - continue to next task only after confirmation

### Additional Occurrences
- **get-shit-done/references/checkpoints.md**, lines 14-16 — Checkpoint types: human-verify (90%), decision (9%), human-action (1%).
- **agents/gsd-executor.md**, lines 100-108 — "If `type='checkpoint:*'`: STOP immediately — return structured checkpoint message. A fresh agent will be spawned to continue."
- **get-shit-done/references/checkpoints.md**, line 5 — Auto-mode: "human-verify auto-approves, decision auto-selects first option, human-action still stops."

## Pattern Description

When execution reaches a checkpoint task, the agent must stop immediately, present structured information to the user, and wait for a response. The agent does NOT continue past checkpoints. In GSD's multi-agent architecture, hitting a checkpoint means the current executor terminates, and a fresh agent will be spawned to continue after the user responds. Three checkpoint types define the interaction contract: human-verify (user confirms visual/functional correctness), decision (user makes an architectural choice), and human-action (user performs a truly un-automatable step like email verification). Auto mode can bypass verify and decision checkpoints but NEVER bypasses human-action.

## Underlying Theory

Checkpoints solve the "fire and forget" problem of autonomous execution. Without defined pause points, the agent would either never ask the human anything (risking major deviations going unnoticed) or ask too frequently (breaking flow). Checkpoints batch human interaction into well-defined, high-value moments. The 90/9/1 distribution reflects a belief that most human involvement is verification (confirming things look right), some is decision-making (choosing between options), and very little is physical action (clicking confirmation emails).

## Mechanism

### Structure
1. Planner places `type="checkpoint:*"` tasks at appropriate points in the plan
2. Executor encounters checkpoint → STOP immediately
3. Executor returns structured checkpoint message (progress, completed tasks, what's needed)
4. User responds (approved/issues/selection/done)
5. Fresh continuation agent spawned with completed task context
6. Continuation agent verifies previous commits exist, resumes from checkpoint

### Enforcement
- **Prompt text**: "STOP immediately" in executor instructions
- **Structural**: Fresh agent spawned for continuation (previous agent terminated)
- **Auto mode**: Configurable bypass for verify/decision, but human-action always stops

### Variations
- **Standard mode**: All checkpoints require user response
- **Auto/Yolo mode**: Verify auto-approves, decision auto-selects first option, human-action still stops
- **Dynamic checkpoints**: Auth gates create human-action checkpoints on-the-fly when CLI auth fails

## Cross-References

### Relies On Assumptions
- Users provide meaningful verification at checkpoints
- The 90/9/1 distribution accurately models human involvement
- Fresh agents can reliably continue from checkpoint state

### Protected By Interceptions
- Checkpoint formatting templates (ensure structured, actionable messages)
- Auto-mode bypass controls (prevent bypassing human-action)

### Composes With Patterns
- Deviation rule judgment (Rule 4 triggers a checkpoint)
- Atomic commit per task (work is committed before checkpoint)
- Thin orchestrator delegation (orchestrator manages checkpoint → continuation flow)

### Instances Across Frameworks
- Superpowers uses "user as approving authority" with pipeline gates, but doesn't formalize checkpoint types or auto-approval modes.
