# Assumption: User Stories Are Independently Implementable and Testable Increments

## Metadata
- **Framework**: spec-kit
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/spec-template.md
- **Lines**: 8-21
- **Quote**:
> <!--
>   IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
>   Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
>   you should still have a viable MVP (Minimum Viable Product) that delivers value.
>
>   Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
>   Think of each story as a standalone slice of functionality that can be:
>   - Developed independently
>   - Tested independently
>   - Deployed independently
>   - Demonstrated to users independently
> -->

### Supporting Evidence
- **File**: templates/commands/tasks.md, lines 135-136 — "**CRITICAL**: Tasks MUST be organized by user story to enable independent implementation and testing."
- **File**: templates/tasks-template.md, lines 161-177 — User story dependencies: "User Story 1 (P1): Can start after Foundational (Phase 2) - No dependencies on other stories / User Story 2 (P2): Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable"
- **File**: templates/tasks-template.md, lines 214-230 — "MVP First (User Story 1 Only): Complete Phase 1: Setup / Complete Phase 2: Foundational / Complete Phase 3: User Story 1 / **STOP and VALIDATE**: Test User Story 1 independently"
- **File**: templates/commands/tasks.md, lines 77-78 — "Validate task completeness (each user story has all needed tasks, independently testable)"

## The Assumption

Spec Kit assumes that features can be decomposed into user stories that are independently implementable, testable, deployable, and demonstrable. Each user story should be a "standalone slice of functionality" that delivers value without depending on other stories. This assumption drives the entire tasks organization: tasks are grouped by user story (not by technical layer), each story phase has its own checkpoint, and the MVP strategy is "implement User Story 1, stop, and validate." The framework assumes that cross-story dependencies can always be factored into a shared "Foundational" phase.

## Why This Is an Assumption

Not all features decompose cleanly into independent user stories. Tightly coupled systems, complex data workflows, or features with extensive cross-cutting concerns may resist this decomposition. For example, a search feature may be useless without a data ingestion story, and a notification feature may be meaningless without the events it monitors. A framework making a different assumption might organize tasks by technical component (data layer, service layer, API layer) or by functional dependency graph rather than by user story independence.

## Implications

This assumption enables an incremental delivery model where each user story is a deployable increment. It supports parallel team development (different developers work on different stories) and MVP scoping (just implement P1 story first). However, it may lead to forced decompositions where stories are artificially separated, creating unnecessary duplication of infrastructure or awkward shared foundations. The "Foundational phase" serves as an escape hatch for shared dependencies, but it must be completed before any story work begins, creating a potential bottleneck.

## Dependencies and Conflicts

### Depends On
- Features can genuinely be decomposed into independent user stories
- Cross-story dependencies can be factored into a shared foundational phase
- Independent testability is achievable for individual stories
- Users think in terms of user journeys with clear boundaries

### Conflicts With
- Technically-organized development (build the data layer, then the service layer, then the API)
- Features with inherently coupled stories (search requires indexing, notifications require events)
- Microservice decomposition where stories cut across service boundaries

### Related Patterns
- Story-organized task decomposition (tasks grouped by user story, not technical layer)
- MVP-first delivery strategy (implement P1, validate, then P2, P3)
- Foundational phase as dependency extraction (shared prereqs before story work)
- Parallel story execution (different developers on different stories)

### Related Interceptions
- Tasks template's [US1], [US2] labels enforce story-based organization
- Phase checkpoints: "At this point, User Story 1 should be fully functional and testable independently"
- Prerequisite validation ensures foundational phase completes before story work
