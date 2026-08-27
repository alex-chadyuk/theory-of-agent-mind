# Pattern: Thin Orchestrator Delegation

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 77-84
- **Quote**:
> Thin Orchestrators: Workflow files (`get-shit-done/workflows/*.md`) never do heavy lifting. They:
> - Load context via `gsd-tools.cjs init <workflow>`
> - Spawn specialized agents with focused prompts
> - Collect results and route to the next step
> - Update state between steps

### Additional Occurrences
- **commands/gsd/execute-phase.md**, lines 16-31 — "Orchestrator stays lean: discover plans, analyze dependencies, group into waves, spawn subagents, collect results. Context budget: ~15% orchestrator, 100% fresh per subagent."

## Pattern Description

Workflow orchestrators deliberately stay at 10-15% context utilization. They never read large files, generate code, or perform analysis. Their entire role is: (1) load context by calling `gsd-tools init`, (2) spawn specialized agents with computed file lists, (3) wait for completion confirmations, (4) update state, and (5) route to the next step. This separation ensures the orchestrator never runs out of context — it can manage arbitrarily many phases, plans, and agents because it never accumulates the content they work with.

## Underlying Theory

If the orchestrator reads all the files and does all the work, it fills its context window and degrades. By delegating all heavy lifting to specialized agents with fresh context, the orchestrator can remain responsive throughout the entire project lifecycle. The pattern trades communication overhead (context reconstruction per agent) for context sustainability (orchestrator never fills up).

## Mechanism

### Structure
1. User invokes command (e.g., `/gsd:execute-phase 3`)
2. Command loads workflow definition
3. Workflow calls `gsd-tools init execute-phase 3` → receives JSON with file paths, model configs
4. Workflow constructs agent prompt with `<files_to_read>` block
5. Workflow spawns agent (may be background for parallelism)
6. Agent writes files directly (SUMMARY.md, commits, etc.)
7. Workflow receives only confirmation (not file contents)
8. Workflow updates STATE.md and routes to next step

### Enforcement
- **Structural**: Workflows reference workflow files, not source code
- **Convention**: Agents write directly to disk, orchestrator reads only confirmations
- **Budget**: Explicit "~15% orchestrator" guideline

### Variations
- **execute-phase**: Orchestrator manages multiple parallel agents across waves
- **plan-phase**: Orchestrator manages planner → checker → re-plan loop
- **new-project**: Orchestrator manages questioning → 4 parallel researchers → synthesizer → requirements → roadmap

## Cross-References

### Relies On Assumptions
- Fresh context per agent (the reason delegation is necessary)
- File-based state suffices (agents communicate through files, not messages)
- Plans are sufficient prompts (PLAN.md + context files = complete agent prompt)

### Protected By Interceptions
- Context depletion warning (alerts if orchestrator accidentally exceeds budget)

### Composes With Patterns
- Wave-based parallel execution (delegation enables parallelism)
- Mandatory initial read (agents reconstruct context from files)
- File-based state persistence (communication medium between orchestrator and agents)

### Instances Across Frameworks
- Superpowers uses controller-worker with context isolation — similar concept but with less explicit budget constraints on the controller.
