# Interception: Anti-Premature-Completion Defense

## Metadata
- **Framework**: Spec Kit
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLMs claiming implementation is complete without verifying quality gates
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/implement.md
- **Lines**: 54-80
- **Quote**:
> **Check checklists status** (if FEATURE_DIR/checklists/ exists):
> [...]
> - **If any checklist is incomplete**:
>   - **STOP** and ask: "Some checklists are incomplete. Do you want to proceed with implementation anyway? (yes/no)"
>   - Wait for user response before continuing

- **File**: templates/commands/implement.md
- **Lines**: 159-171
- **Quote**:
> 9. Completion validation:
>    - Verify all required tasks are completed
>    - Check that implemented features match the original specification
>    - Validate that tests pass and coverage meets requirements
>    - Confirm the implementation follows the technical plan
>    - Report final status with summary of completed work

- **File**: templates/commands/specify.md
- **Lines**: 126-179
- **Quote**:
> **Specification Quality Validation**: After writing the initial spec, validate it against quality criteria:
> [...]
> c. **Handle Validation Results**:
>    - **If items fail**: [...] Re-run validation until all items pass (max 3 iterations)

## The Interception

### Trigger
Activates at multiple pipeline stages: (1) after initial specification generation (quality validation loop), (2) before implementation begins (checklist status check), and (3) after implementation completes (completion validation). The trigger at each stage is the transition from "work" to "done" — the moments when the agent would naturally claim completion.

### Redirect
At each stage, the agent must pass through a validation gate before proceeding:
1. **Specify**: Self-validation loop (max 3 iterations) against quality criteria
2. **Pre-implement**: Checklist status review with user consent for incomplete items
3. **Post-implement**: Multi-point verification (tasks completed, spec match, tests pass, plan followed)

The redirect transforms "I'm done" into "I'm done, and here's the evidence."

### Mechanism
Prompt text specifying validation procedures at three pipeline stages. The specify stage uses an iterative self-validation loop with a cap (max 3 iterations). The pre-implement stage uses a human-in-the-loop gate (STOP and ask). The post-implement stage uses a multi-criteria verification checklist. Each mechanism is tailored to the stage: self-review for specification, user consent for implementation readiness, and evidence-based verification for completion.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent generates a specification and immediately reports "specification complete" without checking for missing sections, unresolved ambiguities, or technology leakage. During implementation, it processes tasks sequentially and reports "implementation complete" without verifying that the output matches the specification or that tests pass. The pipeline produces output that looks complete but contains undetected quality gaps.

### How Common Is This Failure
Very common. LLMs are trained to produce completion markers (final summaries, "done" messages) and tend to generate them prematurely. The three-stage defense suggests that single-point validation was insufficient — premature completion can occur at any pipeline stage.

### Model Specificity
Applies to all LLMs. Premature completion claims are a well-documented failure mode across model families. No evidence of model-specific tuning.

## Layering

### Layer Depth
Composite countermeasure with three first-order layers at different pipeline stages. The specify-stage self-validation (max 3 iterations) is a tight feedback loop; the pre-implement checklist check is a user-gated pause; the post-implement verification is a multi-criteria evidence check. Each layer has a different defense mechanism.

### Related Interceptions
- Checklist status check before implementation (attention director component)
- Specification Quality Validation (embedded in the specify command)
- Task format mandate (enables progress tracking through checkbox completion)
- Read-only analysis (the analyze command provides an additional post-hoc verification)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`

### Based On Assumption
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`
- `spec-kit--development-workflow--linear-pipeline-is-optimal-process`

## Effectiveness

### Evidence of Effectiveness
The three-stage defense covers the most common premature-completion points: after generation, before implementation, and after implementation. The iteration cap (max 3 in specify) prevents infinite validation loops while ensuring multiple review passes. The human-in-the-loop gate before implementation is the strongest defense because it requires explicit user consent rather than relying on the agent's self-assessment.

### Potential Weaknesses
The specify-stage self-validation is self-graded — the same agent that produced the spec validates it, creating a potential for self-approval bias. The post-implement verification relies on the agent's faithful execution of multi-criteria checks, which cannot be independently verified. The checklist-based gate is optional (requires prior `/speckit.checklist` invocation). Projects that skip checklist creation have only the self-validation and post-implementation checks, which are both agent-self-assessed.

### Comparable Approaches
BMAD uses verify-before-claim with definition-of-done checklists. Get-Shit-Done uses four-level anti-stub defense and checkpoint gates. Superpowers uses verification rationalization tables that make the agent argue against completion claims. Spec Kit's approach is less adversarial than Superpowers but more structured than BMAD, with explicit multi-stage validation gates.
