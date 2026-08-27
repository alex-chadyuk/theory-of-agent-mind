# Assumption: Users Will Manually Orchestrate the Pipeline and Invoke Each Stage Sequentially

## Metadata
- **Framework**: spec-kit
- **Category**: user-interaction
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
- **File**: templates/commands/specify.md, lines 4-11 — Handoff metadata suggests but does not automate next steps: "handoffs: - label: Build Technical Plan / agent: speckit.plan / prompt: Create a plan for the spec."
- **File**: templates/commands/plan.md, lines 76-77 — "Command ends after Phase 2 planning. Report branch, IMPL_PLAN path, and generated artifacts." — Each command explicitly terminates and reports, requiring user to invoke the next.
- **File**: templates/commands/clarify.md, lines 24-25 — "This clarification workflow is expected to run (and be completed) BEFORE invoking `/speckit.plan`. If the user explicitly states they are skipping clarification (e.g., exploratory spike), you may proceed, but must warn."
- **File**: templates/commands/implement.md, line 172 — "This command assumes a complete task breakdown exists in tasks.md. If tasks are incomplete or missing, suggest running `/speckit.tasks` first."

## The Assumption

Spec Kit assumes the user is the orchestrator of the development pipeline. Each command (constitution, specify, clarify, plan, tasks, implement) is a discrete unit that the user must explicitly invoke. The framework suggests the next step via handoff metadata and completion reports, but never automatically transitions between stages. The user must: (1) decide when each stage is complete, (2) evaluate the output before proceeding, (3) choose whether to run optional stages (clarify, checklist, analyze), and (4) invoke the next command.

## Why This Is an Assumption

Some users may prefer a more automated pipeline where invoking specify automatically flows through plan, tasks, and implement without intervention. The MAQA extension (Multi-Agent & Quality Assurance) in the community catalog addresses exactly this gap with "fleet orchestrator" capabilities. The framework's choice to keep the user in the loop at every stage reflects a trust model where human review is valued between each transformation. A framework making a different assumption might offer both manual and automated pipeline modes.

## Implications

This assumption means the framework requires an engaged, available user throughout the development process. A user who starts a specification and then becomes unavailable will have a stalled pipeline with no mechanism for autonomous continuation. It also means the pipeline naturally has quality review points between stages (user reads spec before creating plan), but these reviews are implicit rather than enforced — a rushed user can invoke all commands in rapid succession without reviewing intermediate outputs.

## Dependencies and Conflicts

### Depends On
- Users are available and engaged throughout the pipeline
- Users understand the pipeline stages and their proper ordering
- Users can evaluate intermediate outputs (specs, plans) for quality
- Users will run optional quality stages (clarify, checklist, analyze) when appropriate

### Conflicts With
- Autonomous agent workflows (fire-and-forget pipelines)
- get-shit-done's semi-autonomous execution model (agent proceeds unless blocked)
- Community extensions like MAQA Fleet Orchestrator that automate stage transitions

### Related Patterns
- Human-in-the-loop pipeline (user decides stage transitions)
- Handoff metadata pattern (suggest but don't automate next steps)
- Explicit termination pattern (each command reports and stops)

### Related Interceptions
- Handoff labels in command frontmatter guide users to next steps
- Completion reports at end of each command show what was produced
- Prerequisite checks at start of commands verify prior stages were completed
