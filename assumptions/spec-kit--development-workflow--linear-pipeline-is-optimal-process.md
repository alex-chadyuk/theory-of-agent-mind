# Assumption: A Strictly Linear Pipeline (Constitution to Implement) Is the Optimal Development Process

## Metadata
- **Framework**: spec-kit
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 112-153
- **Quote**:
> ### 2. Establish project principles
> Use the **`/speckit.constitution`** command...
> ### 3. Create the spec
> Use the **`/speckit.specify`** command...
> ### 4. Create a technical implementation plan
> Use the **`/speckit.plan`** command...
> ### 5. Break down into tasks
> Use **`/speckit.tasks`**...
> ### 6. Execute implementation
> Use **`/speckit.implement`**...

### Supporting Evidence
- **File**: templates/commands/implement.md, line 172 — "This command assumes a complete task breakdown exists in tasks.md. If tasks are incomplete or missing, suggest running `/speckit.tasks` first to regenerate the task list."
- **File**: templates/commands/tasks.md, lines 63-66 — "Load design documents: **Required**: plan.md (tech stack, libraries, structure), spec.md (user stories with priorities)" — tasks require plan, which requires spec, which requires constitution.
- **File**: templates/commands/plan.md, lines 65-68 — "Load context: Read FEATURE_SPEC and `/memory/constitution.md`" — plan requires both spec and constitution.
- **File**: templates/commands/analyze.md, lines 18-19 — "This command MUST run only after `/speckit.tasks` has successfully produced a complete `tasks.md`."
- **File**: knowledge-base/frameworks/spec-kit.md, lines 31-32 — "The core pipeline (specify -> plan -> tasks -> implement) is a fixed sequence with hard gates."

## The Assumption

Spec Kit assumes that software development is best served by a strictly linear, waterfall-like pipeline: constitution defines principles, specify captures requirements, clarify resolves ambiguities, plan translates to technical design, tasks breaks down work, implement executes. Each stage has prerequisite checks that enforce ordering — tasks cannot run without plan.md, implement cannot run without tasks.md, plan cannot run without spec.md. There is no provision for iterative loops (go back and revise spec from plan insights), parallel exploration (plan two approaches simultaneously), or non-linear workflows.

## Why This Is an Assumption

Many modern development methodologies (agile, lean, iterative prototyping) explicitly reject linear pipelines in favor of iterative cycles. In practice, planning often reveals specification gaps, implementation reveals planning flaws, and the entire process benefits from feedback loops. A framework making a different assumption might support bidirectional navigation between stages (plan insights update spec, implementation insights update plan) or circular workflows (specify -> prototype -> re-specify -> plan). The Iterate extension in the community catalog explicitly addresses this gap, suggesting the core team recognizes it.

## Implications

The linear pipeline means any error or omission in an early stage (e.g., a missing requirement in the specification) propagates forward through all subsequent stages before being discovered. The analyze command provides a late-stage consistency check, but it is read-only — it cannot automatically fix issues. Correction requires the user to manually re-run earlier commands, which may overwrite or conflict with work already done in later stages. This creates a "get it right the first time" pressure on early stages.

## Dependencies and Conflicts

### Depends On
- Early stages produce sufficiently complete output that later stages don't need to backtrack
- Users run optional quality stages (clarify, checklist, analyze) to catch issues before they propagate
- The specification and planning phases can capture enough detail to prevent implementation surprises
- Linear progression is acceptable for the project's risk tolerance

### Conflicts With
- Agile and iterative development methodologies
- Exploratory programming where requirements emerge from implementation
- superpowers' waterfall-with-gates model (similar linearity but with mandatory quality gates and deviation rules)
- Community extensions like Iterate that add bidirectional spec-to-implementation workflows

### Related Patterns
- Prerequisite check pattern (each command verifies prior stage output exists)
- Pipeline stage separation (each command is a discrete transformation)
- Handoff metadata pattern (each command suggests but doesn't automate next steps)

### Related Interceptions
- check-prerequisites.sh validates required input files exist before each command
- Analyze command provides late-stage consistency detection but not correction
- Clarify command provides early-stage ambiguity detection before planning
