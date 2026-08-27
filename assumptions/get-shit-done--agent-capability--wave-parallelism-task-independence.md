# Assumption: Tasks Within a Wave Are Safely Independent

## Metadata
- **Framework**: get-shit-done
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 236-262
- **Quote**:
> During `execute-phase`, plans are grouped into dependency waves:
> ```
> Wave Analysis:
>   Plan 01 (no deps)      -- Wave 1 (parallel)
>   Plan 02 (no deps)      -- Wave 1 (parallel)
>   Plan 03 (depends: 01)  -- Wave 2 (waits for Wave 1)
>   Plan 04 (depends: 02)
>   Plan 05 (depends: 03,04) -- Wave 3 (waits for Wave 2)
> ```

### Supporting Evidence
- **File**: agents/gsd-planner.md, lines 334-347 — File ownership for parallel execution: "No overlap -> can run parallel. File in multiple plans -> later plan depends on earlier."
- **File**: docs/ARCHITECTURE.md, lines 257-262 — Parallel commit safety with `--no-verify` commits and STATE.md file locking
- **File**: agents/gsd-planner.md, lines 312-332 — Vertical slices preferred over horizontal layers to maximize parallelism

## The Assumption

GSD assumes that dependency analysis at the plan level is sufficient to guarantee safe parallel execution within a wave. If the planner declares no dependency between two plans (no `depends_on`), they can execute simultaneously without conflicts. The framework encodes this through file ownership rules: plans that modify different files are considered independent. This assumes that file-level analysis captures all meaningful dependencies -- that there are no implicit dependencies through shared runtime state, database schemas, environment variables, build artifacts, or other side channels.

## Why This Is an Assumption

File-level independence does not guarantee execution independence. Two plans touching different files might both: (1) modify the same database schema (via separate migration files), (2) depend on the same environment variable configuration, (3) install conflicting npm packages, (4) write to the same API namespace causing route conflicts, (5) both start services on the same port. A framework making the opposite assumption might run all plans sequentially, or require explicit runtime-level dependency declarations beyond file ownership.

## Implications

This drives GSD's wave-based parallelism model, which is a key performance optimization. The planner spends significant effort on dependency analysis and file ownership declaration. The framework adds safety mechanisms (--no-verify commits, STATE.md file locking) that acknowledge some conflict is possible but treats these as edge cases rather than fundamental design concerns. When conflicts do occur, they may manifest as subtle bugs rather than clear failures, since the framework assumes independence was verified at planning time.

## Dependencies and Conflicts

### Depends On
- Planner correctly identifies all file dependencies between plans
- No implicit dependencies through shared state, databases, or runtime resources
- Git can handle parallel commits from multiple agents within the same repository

### Conflicts With
- Sequential-execution-only approaches that avoid parallelism complexity
- Approaches that model runtime dependencies (ports, services, databases) not just file dependencies

### Related Patterns
- Vertical slice planning (maximize parallelism by making features independent)
- File ownership declarations in plan frontmatter
- Wave-based execution model

### Related Interceptions
- Plan checker (gsd-plan-checker) validates dependency graphs for cycles and missing references
- --no-verify commits and STATE.md locking provide safety during parallel execution
