# Pattern: USER-TEST Checkpoint Cadence

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: review-gate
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
>             [...]
>             "priority": "high",
>             "dependencies": [str(end)],
>             [...]
>         })

### Additional Occurrences
- `prd-taskmaster/SKILL.md:38` — Core principle: "User Testing Checkpoints: Every 5 tasks".
- `prd-taskmaster/SKILL.md:191–202` — Step 9 mandates inserting the USER-TEST tasks via `script.py gen-test-tasks`.
- `prd-taskmaster/SKILL.md:269–293` — every execution mode lists "Stop at next USER-TEST" except Full Autonomous (which "Auto-complete USER-TEST tasks").
- `prd-taskmaster/SKILL.md.pre-codify:1242–1248` — autonomous-execution rules: "Continue until USER-TEST-{N} reached" + report block "✅ Tasks {start}-{end} completed / 📋 Next: USER-TEST-{N} - User validation required".
- `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py` — runs at USER-TEST cadence (per pre-codify) for accuracy reporting.
- `prd-taskmaster/.taskmaster/scripts/security-audit.py` — runs before the *final* USER-TEST checkpoint.

## Pattern Description

The framework imposes a **fixed every-5-tasks USER-TEST cadence** that segments execution into discrete review windows. Each USER-TEST is reified as a task in the Taskmaster task graph with:

- A formulaic title: `User Validation Checkpoint {N}`.
- A formulaic insertion point: after task `5N` (5, 10, 15, ...).
- A formulaic coverage span: tasks `(5N-4)` through `5N`.
- A formulaic dependency: `[str(end)]` — depends on the last implementation task before the checkpoint.
- A formulaic priority: `high`.
- A pre-templated checklist body covering Functionality, Integration, Acceptance Criteria, and a "What If Tests Fail" recovery procedure.

The checkpoint is the framework's **primary review-gate cadence** at execution time. Where Step 7's PRD validation is a one-shot gate before handoff, USER-TEST is a recurring gate during execution. The pattern's regularity (mechanical, not adaptive) is its signature.

The cadence anchors three other framework processes:
- **Estimation accuracy review**: `learn-accuracy.py` surfaces its report at USER-TEST checkpoints.
- **Security audit**: runs *before* the final USER-TEST.
- **Mode-specific behavior divergence**: Sequential and Parallel pause; Full Autonomous skips; Manual is user-driven.

The cadence also serves as a *batch boundary* for accumulated work review: humans validate 5 tasks at a time, not 1-by-1 (too high-friction) or 20-by-1 (too much accumulated state).

## Underlying Theory

The framework's belief is that batch review at fixed intervals is the right shape for human-in-the-loop validation. Three sub-beliefs:

1. **Continuous review is unsustainable**: asking the user to validate every task creates approval fatigue and slows progress to a crawl. The 5-task batch amortizes attention.

2. **Drift accumulates predictably**: after 5 tasks, the cumulative drift from PRD intent is observable to a human in 5–10 minutes of testing. Larger batches make drift harder to localize; smaller batches don't accumulate enough drift to be worth checking.

3. **Mechanical cadence prevents skipping**: an adaptive cadence ("check when something looks risky") would give the agent room to rationalize delaying checks. A mechanical cadence removes the choice.

The reification as task-graph nodes (rather than as hooks or external triggers) is load-bearing: by making USER-TEST a *task* with `dependencies: [str(end)]`, the framework leverages Taskmaster's dependency engine to *structurally block* downstream tasks until the checkpoint passes. The pattern is engineered into the execution graph, not bolted on.

The choice of "every 5" rather than "every 3" or "every 7" reflects a Miller-chunking belief — humans can hold ~5 items in working memory while validating, but more items overflow attention. The framework hardcodes this as a magic number.

The framework's choice to anchor *other* processes to USER-TEST cadence (accuracy review, security audit) reflects an *attention-economy* belief: the user is already engaged at USER-TEST moments, so additional analytical surfacing is comparatively cheap. Stacking analytics at checkpoints concentrates user-engagement cost.

## Mechanism

### Structure
1. **Generation (Step 9)**: after Step 8's task list is created, `script.py gen-test-tasks --total <count>` returns USER-TEST specs at every-5 cadence.
2. **Insertion**: agent calls `taskmaster add-task` (or MCP equivalent) for each USER-TEST spec; tasks are added to the graph with `dependencies: [str(end)]`.
3. **Encounter (execution)**: when the agent reaches a USER-TEST in the dependency-respecting topological order, execution mode rules halt: "Stop at next USER-TEST".
4. **User interaction**: user runs the manual checklist from the task's `template` field; on pass, types "passed"; on fail, documents in progress.md and creates fix tasks.
5. **Anchor processes**:
   - `learn-accuracy.py` runs (presented to user with adjustment recommendation).
   - Before final USER-TEST: `security-audit.py` produces a category-checklist.
6. **On pass**: agent resumes execution toward the next USER-TEST.
7. **On fail**: "Do NOT continue to next tasks until fixed" (`script.py:551`).

### Enforcement
- **Structural via dependencies**: Taskmaster's dependency engine refuses to start dependent tasks before USER-TEST is marked done.
- **Mechanical generation**: `range(5, total + 1, 5)` — no judgment call about cadence.
- **Mode rules**: "Stop at next USER-TEST" appears in Sequential and Parallel; explicit override in Full Autonomous.
- **Template prose**: USER-TEST body includes "Do NOT continue to next tasks until fixed" — colocated instruction.
- **Final-checkpoint security audit**: bolted on to the last USER-TEST so security review is unmissable.

### Variations
- **Full Autonomous mode**: "Auto-complete USER-TEST tasks" — the only sanctioned skip. Framework explicitly labels this as "Skips user validation".
- **Final checkpoint (last USER-TEST)**: enriched by security-audit.py.
- **Below-5 task projects**: if total task count < 5, no USER-TEST is generated (`range(5, total+1, 5)` returns empty for total < 5).
- **Boundary** (total exactly divisible by 5): USER-TEST inserted *at* the last task; otherwise residual tasks have no terminal checkpoint.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--user-interaction--user-available-every-5-tasks` (expected): user is reachable at checkpoint cadence (~hours to days).
- `prd-taskmaster--user-interaction--miller-chunk-five-validation` (expected): 5 tasks is the right batch size for human validation.
- `prd-taskmaster--agent-capability--taskmaster-dependency-engine` (expected): Taskmaster honors dependencies and blocks downstream tasks.
- `prd-taskmaster--llm-behavior--cannot-self-detect-drift` (expected): LLM cannot reliably notice drift between checkpoints.

### Protected By Interceptions
- "Stop at next USER-TEST" rule — `behavioral-guardrail` against forward motion.
- "Do NOT continue to next tasks until fixed" — `behavioral-guardrail` against fail-then-skip.
- Full Autonomous "Skips user validation" warning — `attention-director` against under-informed mode choice.
- Security-audit before final checkpoint — `attention-director` ensuring security review is part of the cadence.

### Composes With Patterns
- `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints` — the behavioral counterpart.
- `prd-taskmaster--organizational--iterative-refinement-estimate-feedback` — accuracy review piggybacks on this cadence.
- `prd-taskmaster--organizational--review-gate-validate-prd` — sibling review-gate pattern at PRD level.
- `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks` — USER-TEST is a layer in the cascade.

### Instances Across Frameworks
- **BMAD**: `bmad--organizational--review-gate-checkpoints` — sprint-boundary checkpoints; coarser cadence.
- **OpenSpec**: per-artifact pause; finer-grained.
- **Spec Kit**: implementation-time clarification gates; less mechanical.
- **Get-Shit-Done**: planner-validator gates; closer in spirit but at planning stage.

### Theory Linkage
Implements a **review-gate pattern** with **mechanical cadence** as the load-bearing detail. Serves an **autonomy-theory** position toward `graduated-autonomy`: between checkpoints autonomy is high; at checkpoints it collapses. The cadence is the calibration parameter.

Also serves a **compliance-theory** stance toward `structure-based`: validation is engineered as dependency-graph nodes, not as "remember to ask".

## Economic Attributes
- **Cost Tier**: high — every USER-TEST consumes user time, the framework's most expensive resource. With a 40-task ceiling, that's up to 8 USER-TEST checkpoints per project.
- **When to Skip**: Full Autonomous mode only — explicitly labeled as skipping validation.
- **Tradeoff**: substantial user time vs. early drift detection. The 5-task cadence is the framework's bet on amortization rate; the "anchor other processes here" move maximizes value per checkpoint.
