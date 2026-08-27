# Pattern: Wave-Based Parallel Execution

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: commands/gsd/execute-phase.md
- **Lines**: 16-31
- **Quote**:
> Execute all plans in a phase using wave-based parallel execution.
> Orchestrator stays lean: discover plans, analyze dependencies, group into waves, spawn subagents, collect results. Each subagent loads the full execute-plan context and handles its own plan.
> Context budget: ~15% orchestrator, 100% fresh per subagent.

### Additional Occurrences
- **docs/ARCHITECTURE.md**, lines 70-74 — "Every agent spawned by an orchestrator gets a clean context window."
- **agents/gsd-planner.md** — Plans include `wave` and `depends_on` frontmatter fields for dependency tracking.
- **docs/ARCHITECTURE.md** — Wave execution model diagram showing Wave 1 (parallel) → dependency check → Wave 2 (parallel).

## Pattern Description

Wave-based execution groups plans within a phase by their dependencies and executes each wave in parallel. Wave 1 contains all plans with no dependencies (can run simultaneously). Wave 2 contains plans that depend on Wave 1 outputs. Wave 3 depends on Wave 2, and so on. Within each wave, plans execute as fully independent subagents with fresh context windows. The orchestrator stays at ~15% context utilization — it only discovers plans, analyzes dependencies, dispatches agents, and collects confirmations. Each executor agent gets 100% fresh context with precisely curated inputs.

## Underlying Theory

Sequential execution wastes time when independent tasks could run in parallel. But naive full parallelization fails when tasks have dependencies. Wave-based execution solves this by identifying the minimum number of sequential barriers (waves) while maximizing parallelism within each wave. The fresh context per agent prevents cross-contamination between parallel tasks and eliminates the "who goes first" problem — all agents in a wave are independent by construction.

## Mechanism

### Structure
1. Orchestrator discovers all plans in the phase directory
2. Parse each plan's `depends_on` frontmatter field
3. Topological sort into waves (Wave 1: no deps, Wave 2: deps on Wave 1, etc.)
4. For each wave:
   a. Spawn all plans in wave as parallel subagents
   b. Each agent gets fresh 200k context + PLAN.md + project context
   c. Wait for all agents in wave to complete
   d. Collect confirmations (not content — agents write files directly)
5. Proceed to next wave
6. After all waves: run phase verification

### Enforcement
- **Structural**: Plan frontmatter (`wave`, `depends_on`) is set by planner and validated by plan-checker
- **Parallel safety**: `--no-verify` commits prevent pre-commit hook conflicts
- **State locking**: STATE.md updates use lockfile-based mutual exclusion

### Variations
- `--wave N` flag: Execute only a specific wave (for pacing or quota management)
- `--gaps-only` flag: Execute only gap closure plans
- `--interactive` flag: Sequential inline execution (no subagents, pair-programming style)

## Cross-References

### Relies On Assumptions
- Wave parallelism assumes task independence within waves
- Fresh context per agent ensures isolation
- Plans are self-contained prompts

### Protected By Interceptions
- Parallel commit safety (--no-verify + STATE.md locking)
- Context depletion warning (prevents orchestrator context exhaustion)

### Composes With Patterns
- Thin orchestrator delegation (orchestrator dispatches, agents execute)
- Atomic commit per task (each parallel agent commits independently)
- Checkpoint pause protocol (checkpoints within waves stop the agent)

### Instances Across Frameworks
- Superpowers uses controller-worker with context isolation but doesn't formalize wave-based dependency analysis — tasks are sequential within skills.
