# Pattern: Fan-Out via Four-Mode Execution Ladder

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 230–293
- **Quote**:
> ### Step 11: Choose Next Action
>
> Use AskUserQuestion:
>
> **Question**: "PRD and tasks ready. How to proceed?"
> - **Show TaskMaster Commands** (default): Display command reference, then exit skill
> - **Autonomous Execution**: Ask follow-up for execution mode
>
> **If Autonomous Execution selected**, ask execution mode:
> - **Sequential to Checkpoint** (recommended): Tasks one-by-one until next USER-TEST
> - **Parallel to Checkpoint**: Independent tasks in parallel until USER-TEST
> - **Full Autonomous**: All tasks parallel, skip user validation
> - **Manual Control**: User decides each task
>
> **AI judgment**: Recommend mode based on context:
> - First-time/critical: Sequential
> - Experienced/non-critical: Parallel
> - Trusted/time-critical: Full Autonomous
> - Complex/learning: Manual

### Additional Occurrences
- `prd-taskmaster/SKILL.md:259–293` — full mode-rules section: "All Modes Include" + per-mode subsections.
- `prd-taskmaster/SKILL.md.pre-codify:1178–1284` — full pre-codify versions of the four mode templates with literal execution prompts.
- `prd-taskmaster/SKILL.md:62–72` — Step 2's existing-PRD fan-out: "Execute tasks / Update / Create new / Review" — a different 4-way fan-out earlier in the pipeline.
- `prd-taskmaster/.taskmaster/scripts/execution-state.py:36` — `set_mode(mode)` records which fan-out branch was taken; mode is persistent state.

## Pattern Description

At Step 11 (the pipeline's terminal user-decision point), the framework fans the workflow out into **four execution modes** that share infrastructure but differ in autonomy level:

1. **Sequential to Checkpoint** — one task at a time until the next USER-TEST.
2. **Parallel to Checkpoint** — up to 3 independent tasks concurrently until USER-TEST.
3. **Full Autonomous** — up to 5 concurrent tasks; auto-completes USER-TEST tasks; only stops at completion.
4. **Manual Control** — user decides each task; commands are "next task / task {id} / status / parallel {id1,id2}".

The fan-out is structurally engineered: all four modes share the "All Modes Include" section (datetime tracking, progress logging, branch-per-task git policy, rollback support, state tracking). The differences are encoded in per-mode subsections that override only the parallelism/autonomy parameters.

A separate **earlier fan-out** appears at Step 2 with similar structure: existing-PRD detection routes to {execute / update / replace / review}, where:
- Execute jumps directly to Step 11 (re-converging into the same fan-out).
- Update and replace rejoin at Step 6.
- Review terminates at Step 2.

The framework also issues a **mode recommendation** as part of the fan-out: the agent must surface a context-conditional recommendation ("First-time/critical: Sequential; Experienced/non-critical: Parallel; Trusted/time-critical: Full Autonomous; Complex/learning: Manual"). The fan-out is therefore not a blind menu — the agent advocates for a branch.

## Underlying Theory

The framework's belief is that "execute autonomously" is not a single decision but a multi-dimensional one (parallelism × validation × user-involvement), and that users systematically pick wrong modes when given a binary toggle (autonomous on/off). By exposing four named modes with explicit tradeoffs, the framework engineers calibrated mode selection.

The four modes span two axes:
- **Parallelism**: 1 / up-to-3 / up-to-5 / user-controlled.
- **User involvement**: high (Sequential, Manual) / medium (Parallel) / low (Full Autonomous).

The framework's recommendation logic encodes a calibrated theory of which modes fit which contexts:
- **First-time/critical** → Sequential (highest validation density).
- **Experienced/non-critical** → Parallel (reasonable speed with safety).
- **Trusted/time-critical** → Full Autonomous (speed dominates, validation is sacrificed).
- **Complex/learning** → Manual (user wants to learn the codebase or the work is unfamiliar).

The "AI judgment" framing of the recommendation reflects another belief: the agent has enough context after Steps 1–10 (project state, PRD scope, user signals) to advocate; but the user retains the final call. This is a deliberate mode-selection escalation to the user, not a delegation.

The fact that *all four modes share the same execution-rules base* reflects the framework's stance that core discipline (git branching, time tracking, state management, rollback) is mode-independent. Only the *throughput* and *validation cadence* parameters change.

## Mechanism

### Structure
**Fan-out at Step 11**:
1. Agent presents primary fan-out: Show TaskMaster Commands (default) vs. Autonomous Execution.
2. If Autonomous: agent presents secondary fan-out across 4 modes with recommendation.
3. User picks a mode; mode is recorded by `execution-state.py set_mode(mode)`.
4. Pipeline branches into per-mode execution rules.
5. All modes converge on the same per-task discipline (track-time, progress.md, branch-per-task, rollback, state tracking).

**Fan-in via shared infrastructure**:
- All modes write to the same `progress.md`.
- All modes use the same checkpoint tag scheme.
- All modes can be rolled back via the same `rollback.sh`.
- All modes persist state through the same `execution-state.py`.

The fan-out is therefore "branching commands sharing storage" — the storage layer (filesystem state) is the fan-in point that makes mode-switching mid-flight possible.

### Enforcement
- **Per-mode rules in SKILL.md**: each mode has a small spec ("Sequential to Checkpoint" subsection, etc.).
- **Mode persistence**: `execution-state.py:set_mode` writes to `state.json`; the file survives crashes.
- **AskUserQuestion for selection**: structured input rather than free chat.
- **Recommendation is mandatory**: "AI judgment: Recommend mode based on context" — the agent must advocate, not just present options.

### Variations
- **Sequential vs. Parallel concurrency**: 1 vs. up-to-3 vs. up-to-5 task branches active.
- **USER-TEST handling**: Sequential/Parallel pause at USER-TEST; Full Autonomous auto-completes them; Manual leaves to user.
- **Conflict handling**: Parallel and Full Autonomous "Handle merge conflicts automatically"; Sequential and Manual don't reach this case (only one branch at a time).
- **Earlier fan-out at Step 2**: 4-way fan-out for existing-PRD routing, with different rejoin points.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--user-interaction--user-can-pick-mode` (expected): the user understands enough about parallelism × validation tradeoffs to choose.
- `prd-taskmaster--llm-behavior--mode-recommendation-helpful` (expected): the agent's mode recommendation is calibrated enough to anchor user choice.
- `prd-taskmaster--agent-capability--parallel-task-execution` (expected): the host harness can launch up to 5 concurrent tasks with isolated state.
- `prd-taskmaster--development-workflow--git-handles-merge-conflicts` (expected): "automatic" merge conflict handling is feasible.

### Protected By Interceptions
- Mode recommendation language — `attention-director` toward calibrated selection.
- Full Autonomous "Skips user validation" warning (`SKILL.md.pre-codify:818–822`) — `attention-director` against under-informed mode choice.
- Per-mode caveats throughout the section — implicit interceptions against blind selection.

### Composes With Patterns
- `prd-taskmaster--organizational--pipeline-twelve-step` — the fan-out is Step 11 of the pipeline.
- `prd-taskmaster--organizational--parallel-safety-via-branch-isolation` — branch-per-task is what makes higher-parallelism modes safe.
- `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints` — the fan-out's checkpoint behavior differs per mode.
- `prd-taskmaster--behavioral--incremental-delivery-branch-per-task` — the shared discipline base across all modes.

### Instances Across Frameworks
- **Claude Code**: 5-mode autonomy spectrum (default / auto / plan / minimal / worker) — closest analog; PRD-Taskmaster is more execution-focused.
- **BMAD**: party mode and quick mode bypasses (`bmad--economic--quick-flow-bypass`) — coarser fan-out.
- **OpenSpec**: no execution-mode fan-out; relies on tasks-checkbox cadence.
- **Spec Kit**: implementation phase has no parallelism modes.

### Theory Linkage
Implements an **autonomy-theory** position toward `graduated-autonomy`: four discrete points on the autonomy gradient, with the user selecting the point and the agent advocating. Distinct from binary trust / no-trust models.

Also implements an **economic** position (under economic-analyzer's purview): explicit tradeoffs between speed and validation density. Note this for the parallel economic-analyzer agent.

## Economic Attributes
- **Cost Tier**: variable — Sequential is highest validation cost / lowest throughput; Full Autonomous is opposite.
- **When to Skip**: never (mandatory at Step 11), but the four modes themselves represent calibrated cost-tier choices.
- **Tradeoff**: validation density vs. throughput; user time vs. risk. The framework names the tradeoff explicitly rather than hiding it.
