# Pattern: Goal-Backward Reasoning from User Stories

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/spec-template.md
- **Lines**: 8-21
- **Quote**:
> IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
> Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
> you should still have a viable MVP (Minimum Viable Product) that delivers value.
>
> Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
> Think of each story as a standalone slice of functionality that can be:
> - Developed independently
> - Tested independently
> - Deployed independently
> - Demonstrated to users independently

### Additional Occurrences
- **templates/spec-template.md, lines 33-34**: Each story requires `**Acceptance Scenarios**: Given [initial state], When [action], Then [expected outcome]`
- **templates/tasks-template.md, lines 76-98**: Each user story phase includes: goal, independent test criteria, tests (if requested), implementation tasks, and a checkpoint
- **templates/tasks-template.md, lines 215-228**: Implementation strategy structures MVP delivery around User Story 1 first, with subsequent stories as increments

## Pattern Description

Spec Kit structures all specification work backward from user goals. User stories are not auxiliary documentation -- they are the primary organizational unit that cascades through every subsequent artifact. Each user story must be:
1. Prioritized (P1, P2, P3) as a user journey ordered by importance
2. Independently testable -- implementing just one story yields a viable MVP
3. Structured with acceptance scenarios using Given/When/Then format

This goal-backward structure propagates to tasks.md, where each user story becomes its own phase (Phase 3+), with tasks organized within each story rather than by technical layer. The implementation strategy then structures delivery as: complete User Story 1 (MVP) -> validate -> add User Story 2 -> validate -> etc.

The cognitive demand on the agent is to think from user goals backward to required capabilities, rather than from technical components forward to user-facing features.

## Underlying Theory

LLMs tend to organize work by technical similarity (all models together, all services together, all endpoints together) rather than by user value delivery. This "horizontal slicing" produces work that cannot be tested or demonstrated until all layers are complete. By forcing organization around user stories, the framework ensures each unit of work delivers verifiable user value.

The Given/When/Then format for acceptance scenarios forces precise behavioral specification that is directly translatable to test cases, eliminating ambiguity about what "done" means for each story.

## Mechanism

### Structure
1. During /speckit.specify: Agent structures feature as prioritized user stories (P1, P2, P3...)
2. Each story gets: plain language description, priority justification, independent test description, Given/When/Then acceptance scenarios
3. During /speckit.tasks: Each user story becomes its own implementation phase
4. Within each phase: Tests (optional) -> Models -> Services -> Endpoints -> Integration
5. During /speckit.implement: Phases executed in priority order with validation checkpoints between stories
6. MVP = Setup + Foundational + User Story 1 only

### Enforcement
- The spec-template.md structure makes user stories the first mandatory section
- The tasks-template.md maps story labels ([US1], [US2]) to every task
- Checkpoints after each story phase force validation before continuing

### Variations
- The spec template uses P1/P2/P3 priority labels
- The tasks template uses US1/US2/US3 story labels
- Both systems maintain the same ordering, creating traceability from spec through tasks

## Cross-References

### Relies On Assumptions
- That features can be meaningfully decomposed into independently testable user stories
- That priority ordering is stable enough to drive implementation sequence

### Protected By Interceptions
- analyze.md checks for "User stories missing acceptance criteria alignment"
- The tasks command validates "each user story has all needed tasks, independently testable"

### Composes With Patterns
- spec-kit--behavioral--incremental-story-delivery (the delivery strategy that follows from this structure)
- spec-kit--organizational--user-story-parallel-decomposition (the parallelism this enables)
- spec-kit--cognitive--what-not-how-separation (stories are specified in WHAT terms, not HOW)

### Instances Across Frameworks
- Get-Shit-Done uses vertical-slices-over-horizontal-layers with a similar philosophy but without the Given/When/Then acceptance scenario structure
- Superpowers uses decomposition-into-phases but organizes by technical phase rather than user story

### Theory Linkage
Implements vertical slice architecture at the specification level. Aligns with the Agile principle of delivering working software in small, valuable increments. The Given/When/Then format is borrowed from Behavior-Driven Development (BDD).
