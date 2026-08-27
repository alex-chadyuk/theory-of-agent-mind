# Pattern: Phase-Gated Implementation

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: review-gate
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 137-149
- **Quote**:
> 6. Execute implementation following the task plan:
>    - **Phase-by-phase execution**: Complete each phase before moving to the next
>    - **Respect dependencies**: Run sequential tasks in order, parallel tasks [P] can run together
>    - **Follow TDD approach**: Execute test tasks before their corresponding implementation tasks
>    - **File-based coordination**: Tasks affecting the same files must run sequentially
>    - **Validation checkpoints**: Verify each phase completion before proceeding

### Additional Occurrences
- **templates/commands/implement.md, lines 155-163**: Progress tracking: `Report progress after each completed task. Halt execution if any non-parallel task fails. For parallel tasks [P], continue with successful tasks, report failed ones.`
- **templates/commands/implement.md, lines 165-170**: Completion validation: `Verify all required tasks are completed. Check that implemented features match the original specification.`
- **templates/tasks-template.md, lines 196-202**: Phase dependencies explicitly documented with "BLOCKS all user stories" annotation
- **templates/tasks-template.md, lines 59-60**: `**CRITICAL**: No user story work can begin until this phase is complete`

## Pattern Description

The implement command processes tasks strictly phase-by-phase. It cannot skip ahead or interleave tasks from different phases. Within each phase, sequential tasks run in order while [P]-marked tasks can run in parallel. Tasks affecting the same files must run sequentially regardless of [P] markers (file-based coordination).

Key phase gates:
- Setup must complete before Foundational
- Foundational BLOCKS all user stories (explicitly annotated as CRITICAL)
- Each user story phase has a checkpoint before the next can begin
- Polish phase requires all desired stories to be complete

Error handling follows a cascading halt model: any non-parallel task failure halts execution. For parallel tasks, successes continue while failures are reported. After each completed task, the agent reports progress and marks the task as `[X]` in tasks.md.

## Underlying Theory

Without phase gates, an agent might attempt to implement a user story feature before the foundational infrastructure exists, or interleave tasks from different stories in ways that create file conflicts. Phase gates enforce a safe execution order that respects dependencies.

The file-based coordination rule addresses a subtle concurrency hazard: even if two tasks are marked [P] (different functional concerns), they cannot run simultaneously if they modify the same file. This prevents merge conflicts in the agent's output.

## Mechanism

### Structure
1. Parse tasks.md structure: identify phases, task IDs, dependencies, [P] markers, file paths
2. Phase 1 (Setup): execute in order; [P] tasks can run in parallel
3. Phase 2 (Foundational): execute in order; BLOCKS all subsequent phases
4. For each User Story Phase (3+):
   a. If tests exist: write tests first, verify they fail
   b. Execute implementation tasks: models -> services -> endpoints -> integration
   c. [P] tasks can run in parallel (if no file conflicts)
   d. Checkpoint: verify story works independently
5. Final Phase (Polish): execute after all desired stories complete
6. After each task: report progress, mark [X] in tasks.md

### Enforcement
- The "Complete each phase before moving to the next" instruction is explicit
- "Halt execution if any non-parallel task fails" prevents cascading errors
- "Tasks affecting the same files must run sequentially" prevents file conflicts
- Progress marking ([X] in tasks.md) creates visible completion tracking

### Variations
- **Sequential within phase**: tasks without [P] marker run one at a time
- **Parallel within phase**: tasks with [P] marker run simultaneously (if no file conflicts)
- **Error handling for parallel tasks**: continue successful tasks, report failed ones

## Cross-References

### Relies On Assumptions
- That the phase structure in tasks.md correctly captures all dependencies
- That [P] markers correctly identify parallelizable tasks
- That file-path based conflict detection is sufficient

### Protected By Interceptions
- Task failure halts execution (prevents building on broken foundations)
- Progress reporting after each task keeps the user informed
- Completion validation at the end checks against the original specification

### Composes With Patterns
- spec-kit--organizational--user-story-parallel-decomposition (the story structure that phases implement)
- spec-kit--behavioral--incremental-story-delivery (checkpoints between story phases)
- spec-kit--behavioral--checklist-before-implementation (checklists are checked before phase 1 begins)

### Instances Across Frameworks
- Superpowers uses pipeline-with-hard-gates at the command level; Spec Kit applies a similar concept within implementation
- Get-Shit-Done uses wave-based-parallel-execution with a different parallelism model

### Theory Linkage
Implements precedence-constrained scheduling -- executing tasks subject to dependency constraints with maximal parallelism within those constraints. The phase structure is a simplified form of a task dependency DAG.
