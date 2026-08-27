# Pattern: User-Story-Based Parallel Decomposition

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/tasks-template.md
- **Lines**: 164-177
- **Quote**:
> ### Phase Dependencies
> - **Setup (Phase 1)**: No dependencies - can start immediately
> - **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
> - **User Stories (Phase 3+)**: All depend on Foundational phase completion
>   - User stories can then proceed in parallel (if staffed)
>   - Or sequentially in priority order (P1 -> P2 -> P3)
> - **Polish (Final Phase)**: Depends on all desired user stories being complete

### Additional Occurrences
- **templates/tasks-template.md, lines 230-240**: Parallel Team Strategy: `Developer A: User Story 1, Developer B: User Story 2, Developer C: User Story 3`
- **templates/commands/tasks.md, lines 135-136**: `Tasks MUST be organized by user story to enable independent implementation and testing.`
- **templates/commands/tasks.md, lines 173-178**: `Map each entity to the user story(ies) that need it. If entity serves multiple stories: Put in earliest story or Setup phase.`
- **templates/tasks-template.md, lines 186-195**: Parallel opportunity examples including within-story parallelism

## Pattern Description

Spec Kit structures work as a fan-out-fan-in pattern anchored on user stories. After the sequential Setup and Foundational phases complete (the "fan-in point"), all user stories can execute in parallel (the "fan-out"). Each story contains its own models, services, endpoints, and tests -- organized as independent vertical slices rather than shared horizontal layers. The final Polish phase is a "fan-in" that happens after all desired stories are complete.

Within each story, there is also fine-grained parallelism: tasks marked [P] (different files, no dependencies) can execute simultaneously. This creates two levels of parallelism: inter-story (different stories in parallel) and intra-story (independent tasks within a story in parallel).

The decomposition rule for shared entities is explicit: if an entity serves multiple stories, it goes in the earliest story or the Setup phase. This prevents cross-story dependencies that would break parallelism.

## Underlying Theory

Traditional task decomposition groups work by technical layer (all models, then all services, then all endpoints). This creates artificial serialization -- you cannot test any user-facing functionality until all layers are complete. By decomposing around user stories, each parallel branch produces independently testable value.

The fan-out-fan-in structure also maps naturally to multi-agent or multi-developer scenarios where different workers can take different stories without coordination overhead.

## Mechanism

### Structure
1. Setup Phase (sequential): project scaffolding
2. Foundational Phase (sequential): shared infrastructure that blocks all stories
3. Fan-out: each user story becomes an independent phase
   - Within each story: Tests [P] -> Models [P] -> Services -> Endpoints -> Integration
   - [P] tasks within a story can execute in parallel
4. Stories can execute in parallel (multi-agent/multi-developer) or sequentially (priority order)
5. Fan-in: Polish phase after all desired stories complete

### Enforcement
- tasks.md task format requires [US1], [US2] story labels on all story-phase tasks
- The tasks command validates "each user story has all needed tasks, independently testable"
- [P] markers on tasks indicate parallel safety
- Dependency section in tasks.md explicitly documents the fan-out/fan-in structure

### Variations
- **Sequential execution**: P1 -> P2 -> P3 (single developer)
- **Parallel execution**: US1 + US2 + US3 simultaneously (multi-developer or multi-agent)
- **Partial execution**: Only implement US1 (MVP) and stop

## Cross-References

### Relies On Assumptions
- That user stories are genuinely independent after foundational phase
- That shared entities can be identified and placed in Setup or earliest story

### Protected By Interceptions
- Shared entity placement rule prevents hidden inter-story dependencies
- "independently testable" validation in the tasks command

### Composes With Patterns
- spec-kit--cognitive--goal-backward-user-stories (the story structure that feeds this decomposition)
- spec-kit--behavioral--incremental-story-delivery (the delivery strategy that follows from this structure)
- spec-kit--organizational--phase-gated-implementation (phases structure the fan-out/fan-in)

### Instances Across Frameworks
- Get-Shit-Done uses file-ownership-for-parallel-execution and wave-based-parallel-execution for similar intra-task parallelism
- Superpowers uses controller-worker-with-context-isolation for parallel execution but organized by scope, not user story

### Theory Linkage
Implements the fork-join concurrency pattern applied to software development tasks. The fan-out (independent stories) and fan-in (polish phase) mirror the MapReduce paradigm: independent processing followed by aggregation.
