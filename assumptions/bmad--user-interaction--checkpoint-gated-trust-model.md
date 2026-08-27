# Assumption: Users Must Approve at Checkpoints But Not Micro-Manage Execution

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 27-31
- **Quote**:
> ### CHECKPOINT 1
> Present summary. ... HALT and ask human: `[A] Approve` | `[E] Edit`
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked — only the human can change it.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, Lines 57
> Present a summary before proceeding: diff stats (files changed, lines added/removed), `{review_mode}`, and loaded spec/context docs (if any). HALT and wait for user confirmation to proceed.

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 9-10
> Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries". Continue in a single execution until the story is COMPLETE

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 11-12
> ZERO USER INTERVENTION: Process should be fully automated except for initial epic/story selection or missing documents

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md, Lines 23-24
> **WAIT FOR INPUT**: If a menu is presented, halt and wait for user selection
> **CHECK CONTINUATION**: If the step has a menu with Continue as an option, only proceed to next step when user selects 'C'

## The Assumption

BMAD assumes a specific trust model: users approve at designated checkpoints (spec approval, review confirmation, menu selections) but do NOT intervene during execution between checkpoints. Once approved, specs become frozen ("only the human can change it"). Between approvals, agents execute autonomously. Story creation targets "ZERO USER INTERVENTION." Dev-story execution explicitly prohibits pausing for user review unless a HALT condition is triggered. This is a checkpoint-gated trust model: high trust during execution phases, required trust at gate phases.

## Why This Is an Assumption

This assumes users are comfortable delegating execution to agents between checkpoints, and that the checkpoint set is at the right granularity. The opposite assumption would be continuous oversight -- the user monitors and approves each significant action. Another opposite would be full autonomy -- the agent executes the entire workflow without any checkpoints. BMAD's position is between these extremes: structured autonomy with human gates at critical transitions (planning-to-implementation, pre-review-to-review, spec-to-code).

## Implications

The framework builds checkpoint infrastructure: HALT instructions at approval points, "frozen-after-approval" markers for approved content, menu systems with numbered options for user selection, and explicit "STOP and WAIT for user input" instructions. Between checkpoints, agents are explicitly told to NOT stop: "Do NOT propose to pause for review until Step 9 completion gates are satisfied." This creates a rhythm of autonomous sprint followed by checkpoint approval, shaping both the agent's execution pattern and the user's engagement pattern.

## Dependencies and Conflicts

### Depends On
- Users are comfortable with autonomous execution between checkpoints
- Checkpoint placement is at the right granularity (not too frequent, not too rare)
- HALT conditions catch genuine problems that need human intervention
- Agents can be trusted to execute correctly between checkpoints

### Conflicts With
- Continuous oversight models where users approve each action
- Fully autonomous models with no user gates
- Frameworks designed for real-time user monitoring of agent execution

### Related Patterns
- CHECKPOINT markers with HALT and user options
- `<frozen-after-approval>` content locking
- Menu systems with numbered options
- "ZERO USER INTERVENTION" between checkpoints
- Explicit anti-pause instructions

### Related Interceptions
- HALT instructions as forced checkpoint gates
- "frozen-after-approval" as post-approval content protection
- Anti-pause instructions as execution continuity interception

### Theory Linkage
- Trust is gated, not continuous: high trust during execution, verification at transitions
