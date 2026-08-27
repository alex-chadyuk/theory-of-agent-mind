# Pattern: Escalate via USER-TEST Checkpoints

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 514–563
- **Quote**:
> def cmd_gen_test_tasks(args: argparse.Namespace) -> None:
>     """Generate USER-TEST task insertion specs (one every 5 tasks)."""
>     total = args.total
>     tasks = []
>     checkpoint_num = 0
>
>     for i in range(5, total + 1, 5):
>         checkpoint_num += 1
>         start = i - 4
>         end = i
>         tasks.append({
>             "checkpoint_number": checkpoint_num,
>             "title": f"User Validation Checkpoint {checkpoint_num}",
>             "insert_after_task": end,
>             "covers_tasks": f"{start}-{end}",
>             "description": f"Manually test functionality from Tasks {start} to {end}",
>             "priority": "high",
>             "dependencies": [str(end)],
>             "template": (
>                 f"# USER-TEST-{checkpoint_num}: User Validation Checkpoint {checkpoint_num}\n\n"
>                 [...]
>                 f"## If Tests Fail\n"
>                 f"1. Document issue in .taskmaster/docs/progress.md\n"
>                 f"2. Create fix tasks before proceeding\n"
>                 f"3. Do NOT continue to next tasks until fixed\n\n"
>                 f"## When Complete\n"
>                 f'Type "passed" to continue to next tasks.'

### Additional Occurrences
- `prd-taskmaster/SKILL.md:38` — Core principle: "User Testing Checkpoints: Every 5 tasks".
- `prd-taskmaster/SKILL.md:191–202` — Step 9 generates USER-TEST tasks via the script.
- `prd-taskmaster/SKILL.md:269–293` — every execution mode references "Stop at next USER-TEST" except Full Autonomous (which auto-completes them).
- `prd-taskmaster/SKILL.md.pre-codify:1228–1248` — autonomous-execution rules: "Continue until USER-TEST-{N} reached", and the "If task fails tests: retry once, then log and skip" escalation rule.
- `prd-taskmaster/SKILL.md:230–247` — Step 11 Mode-recommendation: the agent surfaces the choice as an escalation moment for the user.

## Pattern Description

The framework's primary escalation mechanism is the **USER-TEST checkpoint** — a special task type inserted automatically every 5 implementation tasks that hard-pauses execution and asks the user to manually validate the previous 5 tasks before allowing further work. The checkpoint is not a notification; it is a *task in the task list* that blocks progression because of its dependencies (`dependencies: [str(end)]` ties it to the last completed implementation task).

The pattern has four moving parts:

1. **Cadence**: every 5 tasks. Hardcoded in `range(5, total + 1, 5)`.
2. **Reification as a task**: USER-TEST appears in Taskmaster's task list with title, description, dependencies, and a checkbox-style markdown template.
3. **Hard pause**: `'Type "passed" to continue to next tasks.'` — the framework requires user input to proceed.
4. **Failure handling**: on test failure, "Document issue in progress.md / Create fix tasks before proceeding / Do NOT continue to next tasks until fixed".

The USER-TEST is the *only* escalation that consumes user time during execution; everything else (smart defaults, mode recommendations, validation warnings) is structured-question or auto-resolved. USER-TEST is the framework's reserved channel for "this needs a human."

A secondary escalation channel exists for **rollback**: at any point during execution, the user can type "rollback to task X" and the agent must (a) STOP current work immediately, (b) run `rollback.sh X`, (c) wait for user confirmation. This is bidirectional — the user escalates *to* the agent (interrupt) rather than the other way.

## Underlying Theory

The framework's belief is that long-running autonomous work drifts in ways the agent cannot self-detect. After 5 tasks, accumulated misinterpretations of the PRD, drift from the intended UX, and integration mismatches become observable to a human in 5–10 minutes of testing — but invisible to the agent which is reasoning from its own output.

The cadence (every 5) is a calibration:
- **Below 5**: too much friction; user feels they're approving every task.
- **Above 5**: too much drift accumulates; debugging which of N tasks introduced an issue becomes hard.
- **Exactly 5**: Miller-style chunk size; humans can hold 5 tasks in working memory while validating.

The framework's reservation of USER-TEST as the *only* execution-time escalation reflects a belief that escalation should be expensive enough to discourage but cheap enough to hit consistently. By making it the only channel, the framework concentrates user attention into specific, predictable moments rather than scattering interruptions throughout.

The "do NOT continue to next tasks until fixed" rule encodes a refusal to let problems compound. The agent cannot rationalize forward motion ("I'll fix it later") because the dependency structure of the next task list literally blocks until USER-TEST is marked done.

## Mechanism

### Structure
1. **Generation (Step 9)**: `script.py gen-test-tasks --total <count>` returns USER-TEST specs every 5 tasks. Each carries `dependencies: [str(end)]` — making the USER-TEST depend on the last task before the checkpoint, so Taskmaster's dependency graph blocks subsequent work.
2. **Insertion**: agent calls `taskmaster add-task` for each USER-TEST spec, with `priority=high`.
3. **Encounter (execution)**: when the agent reaches a USER-TEST task in the dependency graph, the execution mode rules halt: "Stop at next USER-TEST".
4. **User interaction**: the user runs the manual checklist from the task's `template` field; types "passed" or files issues.
5. **On failure**: the agent must (a) document in `progress.md`, (b) create fix tasks, (c) refuse to continue.
6. **On pass**: agent resumes execution toward the next USER-TEST.

### Enforcement
- **Structural via dependencies**: the USER-TEST task depends on the last implementation task; downstream tasks (presumably) depend on the USER-TEST. Taskmaster's dependency engine refuses to start dependent tasks.
- **Mode rules**: every execution mode's spec includes "Stop at next USER-TEST" (Sequential, Parallel) or explicit override (Full Autonomous: "Auto-complete USER-TEST tasks").
- **Template prose**: the USER-TEST task body itself contains "Do NOT continue to next tasks until fixed" — the instruction is colocated with the task.
- **Cadence is mechanical**: the script generates them, the agent doesn't decide whether to insert them.

### Variations
- **Full Autonomous mode** (`SKILL.md:285–288`): "Auto-complete USER-TEST tasks. Only stop when ALL tasks complete." — the framework explicitly relaxes the escalation in this mode and warns "Skips user validation". This is the single legal escape from the cadence.
- **Final USER-TEST**: per `SKILL.md.pre-codify`, security-audit.py runs *before* the final USER-TEST checkpoint, layering an additional check at the last gate.
- **Rollback escalation**: a user-initiated escalation rather than agent-initiated; uses the same incremental-delivery infrastructure (checkpoint tags) for the response.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--user-interaction--user-available-every-5-tasks` (expected): the user is reachable at checkpoint cadence (~hours to days).
- `prd-taskmaster--user-interaction--user-can-test-manually` (expected): the user is technically able to validate functional behavior.
- `prd-taskmaster--llm-behavior--cannot-self-detect-drift` (expected): the LLM cannot reliably notice its own drift between checkpoints.
- `prd-taskmaster--agent-capability--taskmaster-dependency-graph-honored` (expected): Taskmaster's dependency engine blocks dependent tasks correctly.

### Protected By Interceptions
- "Stop at next USER-TEST" rule across all modes — `behavioral-guardrail`.
- Failure-handling instructions in the USER-TEST template — `attention-director` toward fix-before-continue.
- Full Autonomous mode's explicit "Skips user validation" warning (`SKILL.md.pre-codify:818–822`) — `attention-director` against under-informed mode choice.

### Composes With Patterns
- `prd-taskmaster--behavioral--incremental-delivery-branch-per-task` — increments accumulate between checkpoints; checkpoints validate the accumulation.
- `prd-taskmaster--behavioral--recovery-via-rollback-tags` — when USER-TEST fails, rollback may be the response.
- `prd-taskmaster--organizational--user-test-checkpoint-cadence` — the organizational pattern that the cadence implements.
- `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration` — accuracy review runs at USER-TEST cadence.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--sprint-status-state-machine` — checkpoints between sprints; coarser-grained.
- **OpenSpec**: per-artifact pause (after each artifact, agent stops). Finer-grained but not user-driven.
- **Spec Kit**: implementation-time checkpoints handled via `[NEEDS CLARIFICATION]` markers; less escalation-oriented.
- **Claude Code**: pause/auto/plan modes — analog at the harness level rather than per-task.

### Theory Linkage
Implements an **autonomy-theory** position toward `graduated-autonomy`: between checkpoints the agent operates at high autonomy; at checkpoints autonomy collapses to gatekeeper-style review. The cadence calibrates the escalation density.

Also implements a **compliance-theory** stance toward `structure-based`: the user-validation gate is structurally engineered as a dependency-graph node, not as a "remember to ask the user" instruction.

## Economic Attributes
- **Cost Tier**: high — every USER-TEST consumes user time, the framework's most expensive resource.
- **When to Skip**: Full Autonomous mode auto-completes USER-TEST tasks (the only sanctioned skip path). The framework explicitly labels this mode as skipping validation.
- **Tradeoff**: substantial user time investment in exchange for early drift detection. The 5-task cadence is the framework's bet on the right amortization rate.
