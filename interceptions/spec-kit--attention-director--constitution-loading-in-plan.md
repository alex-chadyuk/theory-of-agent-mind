# Interception: Constitution Loading in Plan

## Metadata
- **Framework**: Spec Kit
- **Type**: attention-director
- **Target Failure Mode**: LLMs generating implementation plans that violate project governance principles
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/plan.md
- **Lines**: 65-66
- **Quote**:
> **Load context**: Read FEATURE_SPEC and `/memory/constitution.md`. Load IMPL_PLAN template (already copied).

- **File**: templates/commands/plan.md
- **Lines**: 69-71
- **Quote**:
> - Fill Constitution Check section from constitution
> - Evaluate gates (ERROR if violations unjustified)

- **File**: templates/plan-template.md
- **Lines**: 31-34
- **Quote**:
> ## Constitution Check
>
> *GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*
>
> [Gates determined based on constitution file]

## The Interception

### Trigger
Activates at step 2 of the plan command, before any design work begins. The trigger is the start of the planning phase — the agent must load and process the constitution before generating any architectural decisions.

### Redirect
Forces the agent to evaluate all planned design decisions against constitutional principles. The Constitution Check is structured as a gate: it must pass before Phase 0 research begins, and must be re-checked after Phase 1 design. Violations that cannot be justified produce an ERROR that halts planning.

### Mechanism
Prompt text in the plan command specifying constitution loading as an explicit step, combined with a template structure (plan-template.md) that includes a Constitution Check section with gate semantics. The dual-check design (before Phase 0, after Phase 1) creates a sandwich pattern that catches both pre-existing violations and violations introduced during planning.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent generates implementation plans that violate project governance — choosing technologies the constitution prohibits, ignoring mandatory quality gates, or introducing architectural patterns that conflict with constitutional principles. These violations propagate into tasks and implementation, becoming expensive to discover and correct late in the pipeline.

### How Common Is This Failure
Moderately common. LLMs optimize for local coherence (does this plan make sense for this feature?) rather than global constraints (does this plan comply with project governance?). Without explicit constitution loading, the agent has no access to governance rules and cannot check compliance even if it wanted to.

### Model Specificity
Applies to all LLMs. The failure to check external constraints is not model-specific but a function of context availability — if the constitution is not in the context window, it cannot influence decisions. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order attention director. The dual-check pattern (pre-research and post-design) adds a temporal layering within the same interception.

### Related Interceptions
- Constitution supremacy (defines what happens when violations are found)
- Prerequisite script execution (provides the file paths needed to locate the constitution)
- Read-only analysis (the analyze command separately checks constitution compliance post-hoc)

### Guards Pattern
- `spec-kit--cognitive--what-not-how-separation`

### Based On Assumption
- `spec-kit--user-interaction--constitution-as-ongoing-governance`
- `spec-kit--development-workflow--linear-pipeline-is-optimal-process`

## Effectiveness

### Evidence of Effectiveness
The gate semantics ("Must pass before Phase 0 research") create a hard stop that prevents the pipeline from advancing with violations. The re-check after Phase 1 catches violations introduced during planning itself. The Complexity Tracking table in the plan template (lines 99-103) provides a structured format for documenting justified violations, distinguishing intentional divergence from accidental non-compliance.

### Potential Weaknesses
The constitution loading depends on the file existing at `/memory/constitution.md`. If the file is missing (no `/speckit.constitution` command was run), the agent has no governance to check against. The plan command does not explicitly abort on missing constitution — it fills the Constitution Check section "from constitution" but does not specify behavior when the constitution is absent. This gap could allow ungoverned planning in projects that skip constitution setup.

### Comparable Approaches
No other analyzed framework uses a formal constitution document that gates implementation planning. BMAD uses project briefs that guide but do not gate planning. Get-Shit-Done uses CLAUDE.md as governance but without formal gate semantics. Superpowers uses instruction hierarchies but without a dedicated governance document.
