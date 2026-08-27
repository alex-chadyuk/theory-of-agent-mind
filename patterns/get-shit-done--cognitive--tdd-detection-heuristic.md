# Pattern: TDD Detection Heuristic

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 234-244
- **Quote**:
> TDD Detection
> Heuristic: Can you write `expect(fn(input)).toBe(output)` before writing `fn`?
> - Yes → Create a dedicated TDD plan (type: tdd)
> - No → Standard task in standard plan
>
> TDD candidates (dedicated TDD plans): Business logic with defined I/O, API endpoints with request/response contracts, data transformations, validation rules, algorithms, state machines.
>
> Standard tasks: UI layout/styling, configuration, glue code, one-off scripts, simple CRUD with no business logic.
>
> Why TDD gets own plan: TDD requires RED→GREEN→REFACTOR cycles consuming 40-50% context. Embedding in multi-task plans degrades quality.

### Additional Occurrences
- agents/gsd-planner.md, lines 246-258: Task-level TDD — when a task in a standard plan creates/modifies production code, add `tdd="true"` and a `<behavior>` block to make test expectations explicit before implementation.

## Pattern Description

The planner applies a single-question heuristic to determine whether work should be planned as TDD or standard: "Can you write `expect(fn(input)).toBe(output)` before writing `fn`?" If yes, the work gets a dedicated TDD plan (type: tdd) with its own context window. If no, it becomes a standard task. The heuristic also distinguishes between plan-level TDD (dedicated plan) and task-level TDD (tdd="true" attribute within a standard plan).

## Underlying Theory

TDD's RED→GREEN→REFACTOR cycle consumes 40-50% context — nearly the entire target budget for a plan. Embedding TDD work in multi-task plans pushes executors into the quality degradation zone. By giving TDD work its own plan, the framework ensures the executor has sufficient context for the full cycle. The heuristic itself is grounded in testability: if you can define expected behavior before implementation, tests should drive development. If you can't (UI styling, configuration), TDD overhead is wasted.

## Mechanism

### Structure
1. Apply heuristic: "Can you write `expect(fn(input)).toBe(output)`?"
2. Yes → Create dedicated TDD plan (type: tdd)
3. No → Standard task, but if it creates/modifies production code, consider `tdd="true"` with `<behavior>` block
4. TDD candidates: business logic, API endpoints, data transforms, validation, algorithms, state machines
5. Standard candidates: UI styling, config, glue code, scripts, simple CRUD

### Enforcement
Prompt text with concrete heuristic and candidate lists. The type field in plan frontmatter (execute vs tdd) structurally separates TDD from standard work. The plan-checker can validate that TDD-appropriate work isn't embedded in multi-task standard plans.

### Variations
- **Plan-level TDD**: Dedicated plan with type: tdd, full RED→GREEN→REFACTOR cycle
- **Task-level TDD**: `tdd="true"` attribute on individual tasks within standard plans, with `<behavior>` blocks specifying test expectations

## Cross-References

### Relies On Assumptions
- Context rot degrades output quality (TDD's 40-50% context consumption motivates separate plans)
- Fresh context per agent (TDD plans get their own clean context)

### Protected By Interceptions
- Context budget estimation (TDD plans budget for ~40-50% context usage)
- Nyquist Rule (every verify must include automated command — TDD provides this naturally)

### Composes With Patterns
- Context budget estimation (TDD's known context cost informs budget calculations)
- Vertical slices over horizontal layers (TDD plans are naturally vertical — test + implementation for one capability)

### Instances Across Frameworks
- Superpowers mandates TDD universally (TDD Iron Law) without distinguishing TDD-appropriate from TDD-inappropriate work. GSD's heuristic is more nuanced — it acknowledges that some work (UI styling, configuration) doesn't benefit from TDD.
