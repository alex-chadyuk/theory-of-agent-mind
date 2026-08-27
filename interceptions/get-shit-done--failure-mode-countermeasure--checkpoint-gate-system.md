# Interception: Checkpoint Gate System

## Metadata
- **Framework**: get-shit-done
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Agent executes end-to-end without human oversight, producing unreviewable output
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: get-shit-done/references/checkpoints.md
- **Lines**: 1-8
- **Quote**:
> Plans execute autonomously. Checkpoints formalize interaction points where human verification or decisions are needed.
> Core principle: Claude automates everything with CLI/API. Checkpoints are for verification and decisions, not manual work.
> Golden rules:
> 1. If Claude can run it, Claude runs it
> 2. Claude sets up the verification environment
> 3. User only does what requires human judgment

## The Interception

### Trigger
Checkpoint tasks (`type="checkpoint:*"`) are embedded in plans at strategic points. Three types:
- **human-verify** (90%): After automation completes, human confirms visual/functional correctness
- **decision** (9%): Human makes architectural/technology choices
- **human-action** (1%): Truly un-automatable steps (email verification, 2FA codes)

### Redirect
Agent execution pauses at checkpoint. User receives structured information and provides input. In auto mode, human-verify and decision checkpoints can be auto-approved, but human-action checkpoints ALWAYS stop execution.

### Mechanism
Structural constraint — checkpoints are plan-level constructs (XML task elements) that the executor interprets as stop signals. The executor terminates at checkpoint, and a fresh continuation agent is spawned after user response. This structural separation (different agent instances before and after checkpoint) makes it impossible for the agent to "skip" the checkpoint.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent executes an entire phase without human input, producing code that may have wrong visual design, incorrect architectural choices, or missing integrations. By the time the user sees the output, significant work may need to be redone. Checkpoints batch human review into high-value moments where the human's visual judgment, domain expertise, or decision authority adds the most value.

### How Common Is This Failure
Universal without checkpoints. Autonomous execution without checkpoints is the default LLM behavior — execute all instructions in sequence. The checkpoint system converts this default into a structured human-in-the-loop pattern.

### Model Specificity
Applies to all LLMs used for autonomous execution. The checkpoint types (verify/decision/action) are model-agnostic.

## Layering

### Layer Depth
First-order countermeasure with structural enforcement (agent termination at checkpoint prevents bypass).

### Related Interceptions
- Automation before verification (ensures environment works before checkpoint)
- Deviation Rule 4 (creates dynamic checkpoints for architectural decisions)
- Auto mode controls (configurable bypass for verify/decision checkpoints)
- Context depletion warning (checkpoint placement considers context budget)

### Guards Pattern
- Checkpoint pause protocol (the behavioral pattern this countermeasure enables)
- Pipeline with gates (checkpoints are the gate mechanism)

### Based On Assumption
- Human verification adds value at specific moments (visual, decision, physical)
- 90/9/1 distribution accurately models the types of human involvement needed
- Agent termination at checkpoint prevents bypass (structural enforcement)

## Effectiveness

### Evidence of Effectiveness
The extensive anti-pattern documentation (asking user to run CLI, too many checkpoints, vague verification, broken environments) suggests iterative refinement from real checkpoint failures. The auto-mode exception for human-action checkpoints shows nuanced design — some checkpoints genuinely cannot be automated.

### Potential Weaknesses
1. Checkpoint placement depends on the planner — poorly placed checkpoints reduce value
2. Auto mode bypasses the human verification that checkpoints are designed to enforce
3. Human fatigue from too many checkpoints (addressed by anti-pattern guidance)
4. User may rubber-stamp verification without actually checking

### Comparable Approaches
- Superpowers uses "pipeline with hard gates" — similar concept but gates are between pipeline phases, not within execution. GSD's approach is more granular (within-plan checkpoints) and more formalized (three typed checkpoint categories).
