# Pattern: File Ownership for Parallel Execution

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 334-347
- **Quote**:
> File Ownership for Parallel Execution
> Exclusive file ownership prevents conflicts:
>
> ```yaml
> # Plan 01 frontmatter
> files_modified: [src/models/user.ts, src/api/users.ts]
>
> # Plan 02 frontmatter (no overlap = parallel)
> files_modified: [src/models/product.ts, src/api/products.ts]
> ```
>
> No overlap → can run parallel. File in multiple plans → later plan depends on earlier.

### Additional Occurrences
- agents/gsd-planner.md, lines 410-414: Plan frontmatter template includes `files_modified: []` as a required field, and `depends_on: []` for expressing dependencies derived from file ownership analysis.
- agents/gsd-planner.md, line 485: "Wave numbers are pre-computed during planning. Execute-phase reads `wave` directly from frontmatter."

## Pattern Description

Each plan declares which files it will modify in its frontmatter (`files_modified`). The planner uses file ownership as the primary mechanism for determining parallelism: if two plans have no overlapping files, they can execute in the same wave. If a file appears in multiple plans, the later plan must depend on the earlier one. This creates a deterministic dependency graph from file-level conflict analysis.

## Underlying Theory

Parallel agent execution creates merge conflict risk. If two agents modify the same file simultaneously, one's changes will be lost or conflicted. By requiring exclusive file ownership per wave, the framework eliminates merge conflicts by construction. This is a compile-time (plan-time) guarantee rather than a runtime detection — conflicts are impossible, not merely recoverable.

## Mechanism

### Structure
1. Planner lists `files_modified` for each plan
2. Overlap analysis: compare file lists across all plans
3. No overlap → same wave (parallel). Overlap → `depends_on` relationship → later wave
4. Wave numbers computed from the resulting dependency graph
5. Execute-phase reads wave numbers directly from frontmatter

### Enforcement
Structural constraint — `files_modified` is a required frontmatter field. The execute-phase orchestrator uses wave numbers to dispatch plans. Plans in the same wave execute in parallel subagents. The plan-checker validates dependency correctness.

### Variations
- Pure parallel: All plans in Wave 1 (no file overlap)
- Sequential foundation: Wave 0 for shared files, Wave 1+ for feature-specific files
- Mixed: Some plans parallel, some sequential based on file overlap

## Cross-References

### Relies On Assumptions
- Wave parallelism assumes task independence (file ownership validates this assumption)
- Fresh context per agent (parallel agents can't share file state)
- File-based state suffices for agent communication (file modifications are the unit of work)

### Protected By Interceptions
- Never git add all (prevents accidentally committing files outside ownership)
- Scope boundary enforcement (prevents modifying files outside the plan's declared ownership)

### Composes With Patterns
- Vertical slices over horizontal layers (vertical slices naturally have less file overlap)
- Wave-based parallel execution (file ownership determines wave assignment)
- Atomic commit per task (commits are scoped to owned files)

### Instances Across Frameworks
- No other analyzed framework formalizes file ownership for parallelism. Superpowers uses subagent isolation but doesn't declare file ownership at planning time.
