# Pattern: Worktree Parallel Safety

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: parallel-safety
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-batch-slash-command.md
- **Lines**: 56-57
- **Quote**:
> Once the plan is approved, spawn one background agent per work unit using the Agent tool. **All agents must use `isolation: "worktree"` and `run_in_background: true`.** Launch them all in a single message block so they run in parallel.

### Additional Occurrences

**Work unit independence requirement** (system-prompts/agent-prompt-batch-slash-command.md, lines 29-35):
> Break the work into 5–30 self-contained units. Each unit must:
> - Be independently implementable in an isolated git worktree (no shared state with sibling units)
> - Be mergeable on its own without depending on another unit's PR landing first
> - Be roughly uniform in size

**Framework report on worktrees** (knowledge-base/frameworks/claude-code.md):
> Workers operate in isolated git worktrees to prevent conflicts in parallel implementation.

**Worker mode protocol** (knowledge-base/frameworks/claude-code.md):
> Workers do not spawn further sub-agents.

**Batch decomposition scaling** (system-prompts/agent-prompt-batch-slash-command.md, lines 33-34):
> Scale the count to the actual work: few files → closer to 5; hundreds of files → closer to 30. Prefer per-directory or per-module slicing over arbitrary file lists.

## Pattern Description

For large parallel implementation tasks (/batch), Claude Code enforces physical isolation of parallel workers through git worktrees. Each worker operates in a separate git worktree, making concurrent file edits structurally impossible — two workers cannot edit the same file because they are in different worktrees. This converts the parallel safety problem from a coordination problem (how do agents avoid conflicting?) to a design problem (how is the work decomposed into independent units?).

The design implication is significant: independence is a decomposition requirement, not just a guideline. A work unit that cannot be "independently implementable in an isolated git worktree" fails the decomposition test. The planner must decompose the work such that units have no shared state dependencies. This pushes the coordination cost upstream (into planning) rather than downstream (into runtime conflict resolution).

Workers also cannot spawn further sub-agents, which prevents recursive fan-out and keeps the worker topology flat: coordinator → N workers, no deeper hierarchy.

## Underlying Theory

Parallel file editing without isolation produces merge conflicts that must be resolved after the fact. Conflict resolution is expensive (understanding two parallel changes and their interaction) and error-prone (a wrong merge produces a subtly broken codebase). The framework's theory is that preventing conflicts through isolation is systematically cheaper than resolving conflicts after they occur.

Worktree isolation pushes the cost to decomposition planning: the coordinator must think about whether units have shared state before spawning workers. This is a one-time cost paid during planning. Conflict resolution is a per-conflict cost paid after the fact, and the number of conflicts is hard to predict.

The "no sub-agent spawning" restriction for workers serves a similar function: it prevents coordination complexity from growing as workers spawn further workers. A flat topology is easier to reason about and easier to coordinate.

## Mechanism

### Structure
Worktree isolation setup:
1. Coordinator decomposes work into independent units (verified: no shared state, independently mergeable)
2. Workers spawned with `isolation: "worktree"` and `run_in_background: true`
3. Each worker operates in a separate git worktree
4. Workers implement their unit, simplify, test, commit, create PR
5. Workers report `PR: <url>` as final line
6. Coordinator tracks via status table; no coordination between workers needed

Independence verification (during planning):
- Can this unit be implemented in isolation? (no shared state with sibling units)
- Can its PR be merged independently? (no dependency on another unit's PR landing first)
- Is it roughly uniform in size? (split large, merge trivial)
- Prefer per-directory or per-module slicing

### Enforcement
- `isolation: "worktree"` is a required flag — not optional
- Independence is a unit quality criterion checked during planning
- "Independently implementable in an isolated git worktree (no shared state with sibling units)" — explicit constraint
- Workers prohibited from spawning sub-agents (flat topology)
- "Be mergeable on its own without depending on another unit's PR landing first" — merge independence constraint

### Variations
- **Batch workers**: full worktree isolation with git operations (commit, push, PR)
- **Read-only parallel agents** (Explore, Plan): no isolation needed; agents are read-only
- **Simplify review agents**: no isolation needed; agents are read-only and produce findings, not code

## Cross-References

### Relies On Assumptions
- Work can be decomposed into units with no shared state (this is a strong assumption that may not hold for all codebases)
- Conflict prevention is systematically cheaper than conflict resolution
- A flat coordinator → worker topology is sufficient for large codebase changes
- Git worktrees provide sufficient isolation for parallel implementation

### Protected By Interceptions
- Independence requirement in planning prevents coordinators from creating conflicting units
- `isolation: "worktree"` flag is required (not advisory)
- Worker sub-agent prohibition prevents topology complexity

### Composes With Patterns
- fan-out/fan-in (worktree isolation is the parallel-safety mechanism for the batch fan-out variant)
- phase-gated-decomposition (decomposition planning happens before workers are spawned; independence is verified)
- artifact-cascade (each worker produces a PR as its output artifact; coordinator aggregates)

### Instances Across Frameworks
- **BMAD**: parallel-safety-via-isolation uses a similar concept with file ownership
- **Get-Shit-Done**: file-ownership-for-parallel-execution uses different files per agent
- Claude Code's git worktree isolation is the most physically robust parallel safety mechanism across analyzed frameworks — it prevents conflicts at the filesystem level rather than through coordination protocols
