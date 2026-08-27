# Pattern: Parallel Safety via Branch-per-Task Isolation

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: parallel-safety
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 280–288
- **Quote**:
> ### Parallel to Checkpoint
>
> Same as sequential but launch up to 3 concurrent independent tasks.
> Handle merge conflicts automatically. Stop at USER-TEST.
>
> ### Full Autonomous
>
> Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks.
> Only stop when ALL tasks complete.

### Additional Occurrences
- `prd-taskmaster/SKILL.md:265` — Git policy: "Branch per task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with checkpoint tag" — the isolation primitive.
- `prd-taskmaster/SKILL.md.pre-codify:1252–1258` — Parallel template explicitly: "Launch up to 3 concurrent tasks; Handle merge conflicts automatically; Wait for dependencies before starting dependent tasks; All tasks still follow git policy (branch per task)".
- `prd-taskmaster/templates/CLAUDE.md.template:262–273` — "Identifying Independent Tasks: Independent tasks can run in parallel"; "Dependent tasks must be sequential".
- `prd-taskmaster/templates/CLAUDE.md.template:284–296` — "Only ONE task should be in_progress at a time unless... Tasks are truly independent... You're using agents for some tasks... Parallel tool calls are being executed".
- `prd-taskmaster/templates/CLAUDE.md.template:300–318` — "Parallel Tool Calls: Execute multiple tools simultaneously when independent... Always parallelize when possible".

## Pattern Description

The framework engineers concurrent task execution through **branch-per-task isolation**: every task runs on its own git feature branch (`task-{id}-{slug}`), every subtask on its own sub-branch. Up to N tasks run concurrently (N=3 in Parallel mode, N=5 in Full Autonomous), each on its isolated branch. Merge to main happens only after the task's tests and validations pass.

Three structural defenses make parallelism safe:

1. **Branch isolation**: concurrent tasks cannot interfere because they operate on separate branches. File-level conflicts only manifest at merge time, where the framework prescribes "Handle merge conflicts automatically".

2. **Dependency enforcement**: tasks with declared dependencies (in Taskmaster's task graph) cannot start until their prerequisites complete. The framework relies on Taskmaster's dependency engine to gate parallelism.

3. **Independent-task identification**: `CLAUDE.md.template:262–273` instructs the agent to classify tasks as "Independent" (parallel-safe) vs. "Dependent" (sequential) — the agent cannot launch parallel work without performing this classification.

The pattern composes with `branch-per-task` (always on, all modes) to make parallel execution a natural extension of the sequential discipline. The same git policy that guarantees rollback parameterization also guarantees parallel safety — both depend on the per-task branch as the unit of isolation.

A secondary parallel-safety move appears at the **tool-call level**: `CLAUDE.md.template:300–318` instructs the agent to issue parallel tool calls "when independent" (parallel reads, parallel greps) but never when one operation depends on another's output. This is parallelism within a task, governed by the same independence-test discipline.

## Underlying Theory

The framework's belief is that parallelism is a high-leverage speedup but a high-risk concurrency hazard, and that the only sustainable way to gain the speedup is to engineer isolation by construction. Three sub-beliefs:

1. **File-level concurrency is unsafe**: two tasks editing the same file simultaneously without git's merge machinery is dangerous. Branch isolation pushes the conflict surface to merge time, where it's structurally manageable.

2. **Dependency-based ordering is recoverable**: if task B depends on task A, parallelism is invalid. The framework relies on the dependency graph (Taskmaster's task graph) as the canonical ordering source.

3. **The agent cannot reliably reason about implicit dependencies**: an agent told "go fast" will launch tasks that *seem* independent but share modules, files, or state. The framework forces explicit dependency classification before parallelism is allowed.

The choice of 3 vs. 5 concurrent tasks (Parallel vs. Full Autonomous) reflects a tradeoff between throughput and merge-conflict management overhead. With 5 concurrent tasks, the probability of cross-task conflicts is high enough that "Handle merge conflicts automatically" becomes load-bearing. The framework explicitly acknowledges this risk by labeling Full Autonomous as "Skips user validation".

The parallel-tool-calls discipline (within a task) reflects a smaller-grained version of the same theory: concurrent read operations are safe, concurrent write operations are not. The framework has the agent perform the same independence test at this granularity.

## Mechanism

### Structure

**Task-level parallelism (Parallel / Full Autonomous modes)**:
1. Agent inspects Taskmaster task graph; identifies tasks with no pending dependencies.
2. Agent classifies independent tasks (no shared file mutations, no implicit ordering).
3. Agent launches up to N concurrent task branches (`task-{id}-{slug}`).
4. Each task runs the standard per-task discipline (subtask sub-branches, tests, blind-validator).
5. As tasks complete, agent merges each to main with checkpoint tag.
6. On merge conflicts, agent attempts automatic resolution; on failure, escalates to user.

**Tool-level parallelism (within a task)**:
1. Agent identifies independent tool calls (multiple Reads of different files, multiple Greps with different patterns).
2. Agent issues all calls in a single message.
3. Agent processes all results before deciding next action.
4. If one call's output is needed for the next, calls must be sequential.

### Enforcement
- **Branch policy**: branch-per-task is mandatory across all modes.
- **N-cap on concurrency**: 3 (Parallel) or 5 (Full Autonomous) — explicit upper bound.
- **Dependency-graph gating**: Taskmaster refuses to start tasks with incomplete dependencies (relied-upon, not enforced by PRD-Taskmaster).
- **Tool-call discipline in CLAUDE.md.template**: "Always parallelize when possible" with the qualifier "when independent".
- **No structural enforcement of independence-test**: relies on agent to perform the classification correctly.

### Variations
- **Sequential mode**: one task at a time; parallelism not used at the task level (but tool-level parallelism still applies).
- **Parallel to Checkpoint mode**: up to 3 concurrent tasks; pause at USER-TEST.
- **Full Autonomous**: up to 5 concurrent tasks; no USER-TEST pause.
- **Manual mode**: user can request parallelism via "parallel {id1,id2}" command.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--git-handles-merge-conflicts` (expected): the host's git installation and tooling can resolve most merge conflicts automatically.
- `prd-taskmaster--agent-capability--parallel-task-execution` (expected): the host harness can run up to 5 concurrent task agents.
- `prd-taskmaster--llm-behavior--correct-independence-classification` (expected): the agent reliably distinguishes independent from dependent tasks.
- `prd-taskmaster--agent-capability--taskmaster-dependency-engine` (expected): Taskmaster's task graph correctly enforces dependencies.

### Protected By Interceptions
- "Independent tasks can run in parallel" / "Dependent tasks must be sequential" (CLAUDE.md.template:262–280) — `attention-director` toward classification.
- "Only ONE task should be in_progress at a time unless..." (CLAUDE.md.template:286–290) — `behavioral-guardrail` against unbounded parallelism.
- N-cap (3 or 5) — `behavioral-guardrail` against runaway concurrency.
- "Bad: Dependent operations" example in CLAUDE.md.template:313–316 — `attention-director` for tool-level discipline.

### Composes With Patterns
- `prd-taskmaster--behavioral--incremental-delivery-branch-per-task` — provides the branch-per-task primitive that makes parallelism safe.
- `prd-taskmaster--organizational--fan-out-fan-in-execution-modes` — Parallel and Full Autonomous modes use this safety pattern.
- `prd-taskmaster--behavioral--recovery-via-rollback-tags` — failed parallel branches can be rolled back independently via per-task tags.
- `prd-taskmaster--cognitive--analogical-prd-templating` — the named PRD patterns include explicit dependency graphs to inform classification.

### Instances Across Frameworks
- **BMAD**: `bmad--organizational--parallel-safety-via-isolation` — direct sibling. BMAD uses persona/file-ownership; PRD-Taskmaster uses branch-per-task.
- **OpenSpec**: parallel-archive cascade has known isolation issues (per OpenSpec phase-1); PRD-Taskmaster's branch-per-task is a stronger isolation primitive.
- **Spec Kit**: per-task implementation but no built-in parallel-safety pattern.
- **Claude Code**: parallel tool calls at the harness level; no task-level concurrency primitive.

### Theory Linkage
Implements a **compliance-theory** position toward `structure-based`: parallel safety is engineered via git branches, not via agent discipline. The agent's role is the classification ("is this independent?"); the structural enforcement is the branch isolation.

Also implements an **autonomy-theory** position: higher-autonomy modes (Full Autonomous) are made safe by structural isolation. Without branch-per-task, Full Autonomous would be reckless; with it, individual task failures are containable.

## Economic Attributes
- **Cost Tier**: medium — branch creation and merge overhead per task; merge-conflict resolution may consume time.
- **When to Skip**: Sequential and Manual modes don't use task-level parallelism but still preserve the branch-per-task primitive. Tool-level parallelism is independently encouraged across all modes.
- **Tradeoff**: speed (3–5× throughput) vs. merge-conflict overhead. The framework caps N at 5 to bound the worst-case merge cost.
