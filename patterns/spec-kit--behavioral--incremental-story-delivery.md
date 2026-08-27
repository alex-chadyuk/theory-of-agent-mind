# Pattern: Incremental Story Delivery

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/tasks-template.md
- **Lines**: 215-228
- **Quote**:
> ### MVP First (User Story 1 Only)
> 1. Complete Phase 1: Setup
> 2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
> 3. Complete Phase 3: User Story 1
> 4. **STOP and VALIDATE**: Test User Story 1 independently
> 5. Deploy/demo if ready
>
> ### Incremental Delivery
> 1. Complete Setup + Foundational -> Foundation ready
> 2. Add User Story 1 -> Test independently -> Deploy/Demo (MVP!)
> 3. Add User Story 2 -> Test independently -> Deploy/Demo
> 4. Add User Story 3 -> Test independently -> Deploy/Demo
> 5. Each story adds value without breaking previous stories

### Additional Occurrences
- **templates/tasks-template.md, lines 98**: `**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently`
- **templates/tasks-template.md, lines 121**: `**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently`
- **templates/tasks-template.md, lines 181-185**: `Tests (if included) MUST be written and FAIL before implementation; Models before services; Services before endpoints; Core implementation before integration; Story complete before moving to next priority`
- **templates/commands/implement.md, lines 145-149**: `Phase-by-phase execution: Complete each phase before moving to the next. Respect dependencies. Follow TDD approach. File-based coordination. Validation checkpoints.`

## Pattern Description

Spec Kit structures implementation as a strict sequence of independently deliverable increments organized around user stories. The pattern is: Setup -> Foundational -> User Story 1 (MVP) -> STOP AND VALIDATE -> User Story 2 -> STOP AND VALIDATE -> ... -> Polish. Between each story, there is an explicit checkpoint where the agent verifies the story works independently.

The MVP-first strategy means the agent should be prepared to stop after User Story 1 and have a working, demonstrable product. Each subsequent story adds value incrementally without breaking previous stories. The "STOP and VALIDATE" instruction is significant -- it creates a behavioral pause point that prevents the agent from racing through all stories without verification.

## Underlying Theory

LLMs tend toward "completion bias" -- they want to generate all the code for a feature in one pass rather than building incrementally. This produces large, untested changesets where errors compound across stories. By forcing story-by-story delivery with validation checkpoints, the framework constrains the agent to produce verifiable increments.

The incremental strategy also provides natural rollback points. If User Story 2 introduces a regression, the system can revert to the validated User Story 1 state. Without this pattern, there would be no clean rollback boundaries.

## Mechanism

### Structure
1. Phase 1: Setup (project scaffolding) -- no dependencies
2. Phase 2: Foundational (shared infrastructure) -- blocks ALL stories
3. Phase 3: User Story 1 (P1) -- MVP target
4. **Checkpoint**: validate Story 1 independently
5. Phase 4: User Story 2 (P2) -- adds value without breaking Story 1
6. **Checkpoint**: validate Stories 1 AND 2
7. Phase 5+: Additional stories in priority order
8. Final Phase: Polish & cross-cutting concerns

### Enforcement
- Checkpoint text in tasks-template.md creates explicit pause/validate points
- The "STOP and VALIDATE" instruction in the MVP strategy is a behavioral command
- implement.md's "Phase-by-phase execution: Complete each phase before moving to the next" enforces sequentiality
- Task IDs with [US1], [US2] labels create traceability

### Variations
- **MVP First**: Deliver only User Story 1, validate, potentially stop
- **Incremental Delivery**: Deliver all stories one at a time with validation between each
- **Parallel Team Strategy**: Multiple developers work on different stories simultaneously after foundational phase

## Cross-References

### Relies On Assumptions
- That user stories are genuinely independent (no hidden inter-story dependencies)
- That the agent can verify story correctness at each checkpoint

### Protected By Interceptions
- Checkpoint text creates behavioral pause points
- implement.md marks completed tasks as [X], creating visible progress tracking

### Composes With Patterns
- spec-kit--cognitive--goal-backward-user-stories (the story structure that enables incremental delivery)
- spec-kit--organizational--phase-gated-implementation (the phase structure this pattern follows)
- spec-kit--organizational--user-story-parallel-decomposition (the parallelism available within this pattern)

### Instances Across Frameworks
- Get-Shit-Done uses vertical-slices-over-horizontal-layers with a similar philosophy
- Superpowers uses decomposition-into-phases but without explicit validation checkpoints between phases

### Theory Linkage
Implements incremental integration testing -- each story is a verified increment that maintains system integrity. Aligns with Continuous Integration/Continuous Delivery principles applied to the agent's work process.
