# Interception: Constitution Supremacy

## Metadata
- **Framework**: Spec Kit
- **Type**: priority-override
- **Target Failure Mode**: LLMs silently violating or reinterpreting project governance principles
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/analyze.md
- **Lines**: 24-25
- **Quote**:
> **Constitution Authority**: The project constitution (`/memory/constitution.md`) is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL and require adjustment of the spec, plan, or tasks — not dilution, reinterpretation, or silent ignoring of the principle. If a principle itself needs to change, that must occur in a separate, explicit constitution update outside `/speckit.analyze`.

- **File**: templates/commands/plan.md
- **Lines**: 65-66
- **Quote**:
> **Load context**: Read FEATURE_SPEC and `/memory/constitution.md`. Load IMPL_PLAN template (already copied).

- **File**: templates/commands/analyze.md
- **Lines**: 117-118
- **Quote**:
> - **CRITICAL**: Violates constitution MUST, missing core spec artifact, or requirement with zero coverage that blocks baseline functionality

## The Interception

### Trigger
Activates whenever any artifact (spec, plan, or tasks) conflicts with a principle in the project constitution. The trigger is the detection of a conflict during the analyze command's constitution alignment pass (Detection Pass D, lines 98-100). Constitution conflicts cannot be downgraded in severity — they are automatically CRITICAL regardless of the agent's judgment about their importance.

### Redirect
The redirect is three-fold: (1) the constitution always wins — artifacts must be adjusted, not the constitution; (2) reinterpretation is explicitly prohibited ("not dilution, reinterpretation, or silent ignoring"); (3) changing the constitution requires a separate, explicit process (the `/speckit.constitution` command) outside the analysis scope. This prevents the agent from resolving conflicts by weakening governance.

### Mechanism
Prompt text establishing a non-negotiable precedence hierarchy: constitution > spec > plan > tasks. The automatic CRITICAL severity assignment (line 117) ensures constitution violations surface at the highest priority in the analysis report. The separation of constitution modification into a dedicated command (`/speckit.constitution`) creates a process barrier against casual governance changes.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs resolve conflicts by finding the path of least resistance, which often means silently weakening or reinterpreting governance principles to accommodate the current task. Without constitution supremacy, an agent might resolve a conflict between "no external API dependencies" (constitution) and "integrate with Stripe" (spec) by reinterpreting the constitution principle as "minimize external dependencies" — a subtle dilution that erodes governance over time.

### How Common Is This Failure
Moderately common. LLMs are trained to be helpful and accommodating, making them predisposed to find ways to say "yes" even when governance says "no." The explicit prohibition of "dilution, reinterpretation, or silent ignoring" suggests all three failure modes have been observed.

### Model Specificity
Applies to all LLMs. The tendency to accommodate user requests by softening constraints is a universal sycophancy-adjacent behavior. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order priority override. The separation of constitution modification into a dedicated command is a second-order structural defense that prevents circumvention of the priority override by changing the constitution during analysis.

### Related Interceptions
- Constitution loading in plan (attention director that forces constitution consultation)
- Read-only analysis (prevents the agent from "fixing" constitution violations by modifying the constitution file)
- Template resolution precedence (parallel precedence hierarchy for templates)

### Guards Pattern
- `spec-kit--cognitive--what-not-how-separation` (constitution enforces this at the governance level)

### Based On Assumption
- `spec-kit--user-interaction--constitution-as-ongoing-governance`
- `spec-kit--development-workflow--linear-pipeline-is-optimal-process`

## Effectiveness

### Evidence of Effectiveness
The severity assignment system (lines 117-125) ensures constitution violations cannot be buried among lower-priority findings. The remediation guidance ("require adjustment of the spec, plan, or tasks") provides a clear action path that preserves governance integrity. The dedicated constitution command (`/speckit.constitution`) with version management (semantic versioning, sync impact reports) adds formal process rigor to governance changes.

### Potential Weaknesses
Constitution supremacy depends on the constitution being well-written. Vague constitutional principles (e.g., "keep things simple") could be interpreted inconsistently across analyses. The framework addresses this somewhat through the constitution command's requirement that "Principles are declarative, testable, and free of vague language" (constitution.md line 64), but existing vague constitutions remain a vulnerability.

### Comparable Approaches
Superpowers uses a three-tier instruction hierarchy (CLAUDE.md > project config > user instructions) but without the formal governance process. Get-Shit-Done uses CLAUDE.md precedence with deviation rules. BMAD does not have an equivalent governance concept. Spec Kit's constitution-based governance with explicit supremacy is unique among analyzed frameworks.
