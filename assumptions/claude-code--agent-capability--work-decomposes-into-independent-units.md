# Assumption: Codebase Work Decomposes Into Independently Implementable Units

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-batch-slash-command.md
- **Lines**: 29-34
- **Quote**:
> **Decompose into independent units.** Break the work into ${MIN_5_UNITS}–${MAX_30_UNITS} self-contained units. Each unit must:
> - Be independently implementable in an isolated git worktree (no shared state with sibling units)
> - Be mergeable on its own without depending on another unit's PR landing first
> - Be roughly uniform in size (split large units, merge trivial ones)

### Supporting Evidence
- **File**: system-prompts/agent-prompt-batch-slash-command.md, Lines 34
> Scale the count to the actual work: few files → closer to ${MIN_5_UNITS}; hundreds of files → closer to ${MAX_30_UNITS}. Prefer per-directory or per-module slicing over arbitrary file lists.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 30-31
> **Launch up to ${PLAN_V2_EXPLORE_AGENT_COUNT} ${EXPLORE_SUBAGENT.agentType} agents IN PARALLEL** (single message, multiple tool calls) to efficiently explore the codebase.

## The Assumption

The `/batch` command's entire orchestration model assumes that any "large, parallelizable change" can be decomposed into 5-30 units that are each independently implementable in an isolated git worktree with no shared state. The assumption has two layers: first, that the coordinator agent can correctly identify such decomposition; second, that the real-world codebase changes actually admit this decomposition (i.e., that there exists a valid set of 5-30 non-interdependent implementation units for any given task).

## Why This Is an Assumption

Many software changes are inherently not decomposable this way. Database schema migrations must land in a specific order. API changes require coordinated frontend/backend updates. Refactors that rename a shared interface affect every consumer simultaneously. A framework that acknowledged this would either refuse to parallelize such tasks or implement a merge/integration phase after parallel work. Claude Code's batch model does not include an explicit merge phase — workers create PRs, the coordinator tracks PR URLs, but the actual merge ordering and conflict resolution is left to the user. The architecture implicitly assumes parallelizable = non-conflicting.

## Implications

The batch command is only applicable to a specific class of codebase changes — those that are genuinely additive, modular, and non-interdependent. For tasks outside this class, applying the batch pattern would produce conflicting PRs and require significant manual integration work. The framework does not explicitly scope batch to this class; it expects the coordinator to make this judgment. If the coordinator makes a poor decomposition, the 5-30 workers all write conflicting code and the user faces a merge pile.

## Dependencies and Conflicts

### Depends On
- Coordinator's assessment of task decomposability is reliable
- The codebase is already modular enough that per-directory/per-module slicing is meaningful
- Git worktrees provide true isolation (they do, but only for file-level changes, not logical dependencies)

### Conflicts With
- Reality of tightly-coupled codebases where most changes propagate across modules
- The "read before modifying" assumption, which is harder to satisfy when workers operate in isolated worktrees

### Related Patterns
- Phase gates (plan approval before worker spawn) in the batch orchestration pattern
- Worktree isolation as the enforcement mechanism for independence

### Related Interceptions
- Phase 1 research requirement — coordinator must verify decomposability before spawning workers

### Theory Linkage
- Parallelism-as-default theory: Claude Code consistently treats parallelization as the correct default, and this assumption is required for that theory to hold in the batch context
