# Pattern: Mandatory Initial Read

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-executor.md
- **Lines**: 22-24
- **Quote**:
> CRITICAL: Mandatory Initial Read
> If the prompt contains a `<files_to_read>` block, you MUST use the `Read` tool to load every file listed there before performing any other actions. This is your primary context.

### Additional Occurrences
- All 16 agent definitions include similar mandatory read directives.
- **agents/gsd-executor.md**, lines 28-40 — Secondary mandatory reads: CLAUDE.md, `.claude/skills/`, project-specific patterns.
- **commands/gsd/execute-phase.md**, line 53 — "Context files are resolved inside the workflow via `gsd-tools init execute-phase`" — the init system pre-computes which files each agent must read.

## Pattern Description

Every GSD agent must begin by reading a specified set of files before taking any action. The `<files_to_read>` block in the agent's prompt lists the exact files to load, pre-computed by the workflow orchestrator via `gsd-tools init`. This ensures the agent has all necessary context — project state, plan details, user decisions, project conventions — before it begins work. The pattern is enforced through prompt-level CRITICAL/MUST language rather than structural constraints.

## Underlying Theory

Fresh-context agents start with no knowledge of the project. Without mandatory initial reads, agents would begin acting on the prompt alone, missing project conventions (CLAUDE.md), user decisions (CONTEXT.md), prior state (STATE.md), and plan details (PLAN.md). This could lead to work that contradicts established decisions, violates project conventions, or duplicates already-completed tasks. The pattern is the cost of the fresh-context architecture — each new agent must reconstruct its working knowledge from files.

## Mechanism

### Structure
1. Workflow orchestrator calls `gsd-tools init <workflow> <phase>` to compute required files
2. Orchestrator constructs `<files_to_read>` block in agent prompt
3. Agent reads ALL listed files before any other action
4. Agent also reads CLAUDE.md and project skills if they exist
5. Only then does the agent begin execution

### Enforcement
- **Prompt-level**: CRITICAL keyword + MUST language
- **Structural**: The init system generates the file list, ensuring consistent context loading
- **No hard gate**: The agent could theoretically skip reads, but the prompt language is as strong as possible

### Variations
- **Executor**: Reads PLAN.md, STATE.md, CLAUDE.md, project skills
- **Verifier**: Reads PLAN.md, SUMMARY.md, ROADMAP.md, STATE.md
- **Planner**: Reads CONTEXT.md, RESEARCH.md, REQUIREMENTS.md, ROADMAP.md, STATE.md

## Cross-References

### Relies On Assumptions
- Fresh context per agent (the reason initial reads are necessary)
- File-based state suffices (all necessary context is in files)

### Protected By Interceptions
- Analysis paralysis guard (prevents reading too many files without acting)

### Composes With Patterns
- Thin orchestrator delegation (orchestrator computes file list, agent reads)
- Goal-backward verification (verifier reads plan + summary to compare against code)

### Instances Across Frameworks
- Superpowers framework uses session-start hook injection to pre-load context, but doesn't have per-agent file read lists.
