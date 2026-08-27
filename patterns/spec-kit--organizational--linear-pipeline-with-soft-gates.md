# Pattern: Linear Pipeline with Soft Gates

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 4-10 (YAML frontmatter)
- **Quote**:
> handoffs:
>   - label: Build Technical Plan
>     agent: speckit.plan
>     prompt: Create a plan for the spec. I am building with...
>   - label: Clarify Spec Requirements
>     agent: speckit.clarify
>     prompt: Clarify specification requirements
>     send: true

### Additional Occurrences
- **templates/commands/plan.md, lines 4-7**: Handoffs to `speckit.tasks` ("Break the plan into tasks") and `speckit.checklist`
- **templates/commands/tasks.md, lines 4-10**: Handoffs to `speckit.analyze` ("Run a project analysis for consistency") and `speckit.implement` ("Start the implementation in phases")
- **templates/commands/clarify.md, lines 3-5**: Handoff to `speckit.plan`
- **templates/commands/implement.md, lines 4-5**: Scripts with `--require-tasks` flag enforce tasks.md existence
- **templates/commands/analyze.md, lines 17-18**: Goal states "This command MUST run only after /speckit.tasks has successfully produced a complete tasks.md"

## Pattern Description

Spec Kit defines a linear pipeline: constitution -> specify -> clarify -> plan -> tasks -> implement. Each command's YAML frontmatter includes `handoffs` that suggest the next command(s) in the pipeline. These handoffs are "soft gates" -- they recommend the next step but do not strictly enforce it. The user can skip stages (e.g., skip clarify and go directly from specify to plan).

However, some gates are harder than others. The implement command requires tasks.md to exist (enforced by the `--require-tasks` script flag). The analyze command states it "MUST run only after /speckit.tasks." The plan command requires spec.md. These prerequisite checks create a partial ordering that prevents running downstream commands without upstream artifacts.

The pipeline also includes optional side branches: clarify (between specify and plan), checklist (between plan and tasks or before implement), and analyze (between tasks and implement). These are not on the critical path but enhance quality.

## Underlying Theory

Unbounded autonomy in agents leads to skipping steps -- an agent given a feature description might jump directly to implementation. The linear pipeline forces a cognitive journey through increasing levels of detail: user needs (spec) -> ambiguity resolution (clarify) -> technical design (plan) -> task decomposition (tasks) -> code generation (implement). Each stage produces artifacts that constrain the next.

The "soft" nature of gates reflects pragmatism: experienced users may legitimately skip stages for simple features, while the framework ensures they cannot skip essential prerequisites (e.g., implementing without a task list).

## Mechanism

### Structure
1. `/speckit.constitution` -> Creates/updates project principles
2. `/speckit.specify` -> Creates feature specification (spec.md)
3. `/speckit.clarify` -> [OPTIONAL] Resolves ambiguities in spec
4. `/speckit.plan` -> Creates implementation plan (plan.md + artifacts)
5. `/speckit.checklist` -> [OPTIONAL] Creates domain-specific quality checklists
6. `/speckit.tasks` -> Creates task breakdown (tasks.md)
7. `/speckit.analyze` -> [OPTIONAL] Cross-artifact consistency check
8. `/speckit.implement` -> Executes tasks phase by phase

### Enforcement
- Handoffs in YAML frontmatter suggest next commands (soft)
- Prerequisite scripts verify required artifacts exist (hard for implement, plan)
- The `--require-tasks` flag on implement's script makes tasks.md mandatory
- analyze.md's "MUST run only after /speckit.tasks" is a prompt-level gate

### Variations
- **Minimal path**: specify -> plan -> tasks -> implement (skip clarify, checklist, analyze)
- **Full quality path**: constitution -> specify -> clarify -> plan -> checklist -> tasks -> analyze -> implement
- **Iterative path**: specify -> clarify -> specify (update) -> plan -> ... (loops back allowed)

## Cross-References

### Relies On Assumptions
- That a linear progression from specification to implementation produces better outcomes
- That agents need explicit stage boundaries to avoid premature implementation

### Protected By Interceptions
- Prerequisite scripts prevent running downstream commands without required artifacts
- The clarify command warns about "downstream rework risk" if skipped

### Composes With Patterns
- spec-kit--organizational--artifact-cascade (artifacts from each stage feed the next)
- spec-kit--behavioral--prerequisite-script-execution (scripts enforce stage prerequisites)
- spec-kit--behavioral--checklist-before-implementation (checklists as optional quality gates)

### Instances Across Frameworks
- Superpowers uses pipeline-with-hard-gates (no user override, strict ordering)
- Get-Shit-Done uses plan-check-replan-loop (iterative rather than linear)
- Spec Kit's soft-gate approach is a middle ground between the two

### Theory Linkage
Implements progressive refinement -- each stage adds detail and reduces ambiguity. The pipeline structure ensures information flows in one direction (spec -> plan -> tasks) with each transformation being traceable.

## Economic Attributes
- **Cost Tier**: varies -- the minimal path costs less than the full quality path
- **When to Skip**: Individual optional stages (clarify, checklist, analyze) can be skipped for speed
- **Tradeoff**: More stages = more quality assurance but higher total token cost. The framework allows users to choose their quality/speed tradeoff by selecting which optional stages to include.
