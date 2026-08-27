# Pattern: Bulk-Archive Agentic Conflict Resolution Spend

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/bulk-archive-change.ts
- **Lines**: 52-82
- **Quote**:
> 4. **Detect spec conflicts**
>
>    Build a map of `capability -> [changes that touch it]`:
>
>    ```
>    auth -> [change-a, change-b]  <- CONFLICT (2+ changes)
>    api  -> [change-c]            <- OK (only 1 change)
>    ```
>
>    A conflict exists when 2+ selected changes have delta specs for the same capability.
>
> 5. **Resolve conflicts agentically**
>
>    **For each conflict**, investigate the codebase:
>
>    a. **Read the delta specs** from each conflicting change to understand what each claims to add/modify
>
>    b. **Search the codebase** for implementation evidence:
>       - Look for code implementing requirements from each delta spec
>       - Check for related files, functions, or tests
>
>    c. **Determine resolution**:
>       - If only one change is actually implemented -> sync that one's specs
>       - If both implemented -> apply in chronological order (older first, newer overwrites)
>       - If neither implemented -> skip spec sync, warn user
>
>    d. **Record resolution** for each conflict:
>       - Which change's specs to apply
>       - In what order (if both)
>       - Rationale (what was found in codebase)

### Additional Occurrences
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts`** is the framework's longest workflow template at **496 lines** (`wc -l`), nearly 2× the next-longest archive-change.ts (279) and verify-change.ts (340).
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:236-247`**: 12-line guardrail block at the end — the densest single-block of interceptions in the framework.
- **`OpenSpec/openspec-parallel-merge-plan.md`**: documents the open data-loss bug that bulk-archive's agentic resolution is designed to mitigate — "today's 'replace-only' archive can drop sibling scenarios when two changes touch the same requirement." The agentic conflict-resolution path exists because the deterministic merger is known to be lossy.
- **`OpenSpec/src/core/profiles.ts:14`**: bulk-archive is in `ALL_WORKFLOWS` (line 28) but **not** in `CORE_WORKFLOWS` (line 14) — the framework's most expensive skill is opt-in.
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:82-105`**: also requires producing a consolidated status table — additional reasoning + presentation cost.

## Pattern Description

`bulk-archive-change` is OpenSpec's most computationally and reasoning-expensive skill. When the user selects ≥2 changes that touch overlapping capabilities, the skill invokes a **codebase-search-driven** conflict resolution loop:

1. For each conflicting capability, read all conflicting delta specs
2. Search the codebase for implementation evidence per requirement (multiple grep/Read invocations per delta)
3. Decide resolution: implemented-by-one / implemented-by-both / implemented-by-neither
4. If both: apply in chronological order (older-first, newer-overwrites)
5. Record rationale for each decision
6. Present the resolution table for user confirmation
7. Then perform the per-change archive

The reasoning chain is deep: capability identification (parse `### Requirement: <name>` headers) → keyword extraction → codebase search → file-content reasoning → temporal ordering → resolution decision → traceable justification. For N conflicting changes touching M capabilities, this is approximately `N × M` codebase-search rounds, each with multi-file reasoning.

By contrast, every other archive path in the framework (`archive-change`, `sync-specs`) is "replace-only" — it just overwrites the relevant section of the main spec with the delta content. Bulk-archive is the only place OpenSpec asks the agent to *reason about whether the codebase actually supports the spec change*.

## Underlying Theory

OpenSpec's bulk-archive cost concentration reflects a recognition that **the brownfield-merge case is the hardest case** the framework faces:

1. **Brownfield is the framework's identity.** "Brownfield-first" is one of OpenSpec's four philosophy slogans (`README.md:32`). When two changes touching the same capability both archive, the framework's identity-claim is on the line. A silent data-loss bug here — and `openspec-parallel-merge-plan.md` documents that exactly such a bug exists in the deterministic path — would falsify "brownfield-first."

2. **Deterministic merge is provably lossy for the 2-changes-1-capability case.** The plan document explicitly describes how `MODIFIED Requirements` blocks can drop sibling scenarios when applied serially with replace-only semantics. The framework knows. Rather than ship a fix in code (`openspec-parallel-merge-plan.md` lists fingerprints, rebase, and conflict markers as proposed but **none implemented in 1.3.1**), the framework ships an **agentic mitigation**: spend reasoning tokens to do the merge correctly when humans select multiple-change archive.

3. **Spend the most where the cost of being wrong is highest.** Bulk-archive is the framework's most expensive skill because it's also the framework's highest-stakes skill — getting it wrong silently corrupts the source-of-truth specs in production.

The cost-quality position is starkly asymmetric within OpenSpec: most skills are "lightweight, fluid, non-blocking"; bulk-archive is "expensive, careful, status-table-confirmed." The asymmetry is intentional.

## Mechanism

### Structure
```
bulk-archive(selected_changes):
  for change in selected_changes:                    # data gathering
    fetch_status_json(change)                        #   1 CLI call per change
    read_tasks_md(change)                            #   1 file read per change
    enumerate_delta_specs(change)                    #   N requirement extractions

  capability_map = build_overlap_map(...)             # in-context reasoning

  for capability, conflicting_changes in capability_map:
    if len(conflicting_changes) >= 2:                # AGENTIC RESOLUTION
      for change in conflicting_changes:
        for requirement in deltas[change]:
          search_codebase(keywords_from(requirement)) # 1+ grep/Read per requirement
        classify(requirement_implementation_state)   # multi-file reasoning
      resolve_chronologically_or_warn(...)
      record_rationale(...)

  show_consolidated_status_table()                    # presentation reasoning
  await_user_confirmation()                           # AskUserQuestion

  for change in confirmed:
    perform_archive(change)                          # 1 mv per change
```

### Enforcement
- Skill prompts mandate the steps in numbered order (`bulk-archive-change.ts:36-200`)
- Resolution rationale must be recorded ("Record resolution for each conflict ... Rationale (what was found in codebase)" — line 81)
- The 12-line guardrail block at the end (lines 236-247) reinforces: "Detect spec conflicts early," "When both changes are implemented, apply specs in chronological order," "Skip spec sync only when implementation is missing (warn user)"
- User confirmation is required before any archive happens (single confirmation for entire batch — line 243)

### Variations
- For 1 selected change with no conflicts: the agentic-resolution path is **skipped entirely**. Bulk-archive degenerates to `archive-change` minus the per-change confirmation.
- For N changes with no overlapping capabilities: data gathering scales linearly, but no expensive resolution.
- The most expensive case is exactly the case OpenSpec was built to handle: parallel brownfield deltas touching shared capabilities.

## Cross-References

### Relies On Assumptions
- That the agent can do reliable keyword-based codebase searches and correctly infer implementation presence/absence (the same probabilistic-reasoning assumption verify-change makes — see `OpenSpec/src/core/templates/workflows/verify-change.ts:147-153`)
- That chronological ordering (older-first, newer-overwrites) is the right resolution heuristic when both changes are implemented (a temporal-priority assumption, not necessarily correct for all merge cases)
- That high reasoning tokens are available — bulk-archive on a small model would degrade silently into a deterministic-merge equivalent

### Protected By Interceptions
- The 12-line guardrail block (lines 236-247) — the framework's densest interception cluster
- "Skip spec sync only when implementation is missing (warn user)" — bias toward conservatism when uncertain
- "Use single confirmation for entire batch" — surfaces the resolution rationale to the user *before* any irreversible archive happens, so a wrong agentic decision can be caught

### Composes With Patterns
- `open-spec--economic--non-blocking-verify-investment` (verify is non-blocking; bulk-archive is the *one* place the framework spends heavily on correctness even though it's also non-blocking — they are economic mirror images)
- `open-spec--economic--uniform-high-tier-model-recommendation` (the framework recommends Opus 4.5 / GPT 5.2 in part because skills like bulk-archive depend on deep reasoning)
- `open-spec--economic--always-ask-change-selection` (bulk-archive is the most extreme application — multi-select prompt + per-conflict resolution-rationale display)

### Instances Across Frameworks
- **Spec Kit** (`spec-kit--economic--analyze-as-optional-quality-layer`): the analyze command does similar cross-artifact correlation but doesn't do codebase-search-driven implementation verification. Less expensive, less brownfield-aware.
- **BMAD** (Quick Flow / Code Review): heavy review investment, but at the *single-story* level, not the multi-change merge level. BMAD's review is per-story; OpenSpec's bulk-archive is per-merge-conflict.
- **Claude Code** (`/batch` worker mode): parallel implementation with worktree isolation prevents merge conflicts at the file system level. OpenSpec accepts that conflicts will happen at the spec level and pays to resolve them post-hoc.

OpenSpec's bulk-archive is **the only analyzed pattern** that does codebase-evidence-based merge-conflict adjudication via agent reasoning rather than via parser logic.

### Theory Linkage
This pattern reveals OpenSpec's `error-theory` priorities. The framework's worst-case error is **silent spec corruption on parallel brownfield archive** — a failure mode that would falsify the framework's identity claim. Spending the most expensive reasoning skill on the highest-stakes case is the framework's risk-prioritized investment. It also expresses an `autonomy-theory` position: the framework will let the agent make sophisticated merge decisions, but only with the user's explicit confirmation surfaced via a status table.

## Economic Attributes
- **Cost Tier**: high — the framework's highest-cost skill, scaling as `O(N × M × codebase_search_cost)` where N = conflicting changes, M = overlapping capabilities, codebase_search_cost = depth of grep/Read needed to find implementation evidence per requirement.
- **When to Skip**: Default — bulk-archive is in the expanded `custom` profile only, not in `core`. Even when installed, it can be skipped by archiving changes one-at-a-time via the cheaper `archive-change` (which uses replace-only semantics and accepts the documented data-loss risk for the parallel-deltas case). Skipping costs **correctness** in the brownfield-merge case; the deterministic alternative is known-lossy.
- **Tradeoff**: Gains spec-corruption-mitigation in the framework's hardest case (multi-change brownfield merges where two deltas touch the same requirement), with traceable per-conflict rationale surfaced to the user. Sacrifices token efficiency (deepest reasoning chain in the framework), latency (multi-round codebase search per requirement), and predictability (agentic resolutions vary by model and codebase state). The framework explicitly chooses *expensive correctness over cheap predictability* on this one path — and concentrates almost all its non-default cost expenditure here.
