# Interception: Retry Once, Then Log and Skip — Cascade Circuit Breaker

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0 (rules from `SKILL.md.pre-codify` v2.0; remain authoritative for autonomous-execution mode rules)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Cascade-failure mode — the agent gets stuck in an indefinite retry loop on a single failing task, blocking all downstream work and eventually exhausting context, time, or token budget
- **Delivery Mechanism**: prompt-text (autonomous-execution mode rules)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md.pre-codify`
- **Lines**: 1228-1248
- **Quote**:
> AUTONOMOUS EXECUTION RULES:
> - Do NOT ask user for input unless critical error
> - If task fails tests: retry once, then log and skip
> - If dependency missing: log and skip
> - Continue until USER-TEST-{N} reached
> - Update execution state after each task
>
> ROLLBACK SUPPORT:
> If user types "rollback to task X" at ANY TIME:
>   1. STOP current work immediately
>   2. Run: bash .taskmaster/scripts/rollback.sh X
>   3. Wait for user confirmation
>   4. Resume as user directs
>
> WHEN COMPLETE:
> Stop and report:
> "✅ Tasks {start}-{end} completed
> 📋 Next: USER-TEST-{N} - User validation required
> 📝 Progress: .taskmaster/docs/progress.md
> 🌳 Git: All tasks merged with checkpoints"

- **File**: `prd-taskmaster/SKILL.md` (v3.0)
- **Lines**: 269-288
- **Quote**:
> ### Sequential to Checkpoint
> Execute tasks one-by-one. For each task:
> ...
> 7. Stop at next USER-TEST for user validation
>
> ### Parallel to Checkpoint
> Same as sequential but launch up to 3 concurrent independent tasks.
> Handle merge conflicts automatically. Stop at USER-TEST.
>
> ### Full Autonomous
> Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks.
> Only stop when ALL tasks complete.

(Note: v3.0 SKILL.md does *not* repeat the explicit retry-once-then-skip rule; it survives only via the pre-codify reference, the embedded execution prompts, and the every-5-tasks USER-TEST cadence.)

## The Interception

### Trigger
Active during autonomous execution modes (Sequential, Parallel, Full). Triggered when:
- A task's tests fail after first implementation attempt
- A task's dependencies are missing/unresolvable

The trigger is *task-level*, not subtask-level — each task gets one retry, then yields.

### Redirect
Three-step redirect:
1. **Bound the retry**: exactly one retry, no exponential backoff or escalation.
2. **Log the failure**: append to `progress.md` and execution state — preserves the failure record for the human to review at the next USER-TEST.
3. **Skip and continue**: move to the next task. Do not block on the failure. Do not request user input ("Do NOT ask user for input unless critical error").

The implicit redirect is: convert each failure from a *blocking event* into a *logged anomaly* until the next human checkpoint absorbs them in batch.

### Mechanism
**Bounded-retry circuit breaker**: a hard upper bound (one retry) prevents the failure from monopolising agent budget. **Log-and-continue** preserves observability without sacrificing forward progress. **Defer-to-checkpoint** routes accumulated failures to the every-5-tasks USER-TEST gate where the human can triage in aggregate.

This is a layered defence:
- **Inner layer**: the retry-once rule prevents agent thrash on a single task.
- **Outer layer**: the every-5-tasks USER-TEST gate (`gen-test-tasks` subcommand, lines 514+ of `script.py`) catches the accumulated `log-and-skip` failures.
- **Outermost layer**: `rollback.sh` (`failure-mode-countermeasure--rollback-backup-branch-before-reset`) provides recovery if the human discovers systemic failure at USER-TEST.

The inner layer prevents thrash; the outer layer prevents thrashed-state from going unnoticed; the outermost layer enables recovery.

## Failure Mode Analysis

### What Goes Wrong Without This
**Without the retry bound**: agent enters infinite retry loop on a flaky test, exhausts context window, eventually stalls. This is the canonical cascade-failure mode for autonomous execution — one stuck task drags down the entire run.

**Without the skip rule**: agent stops on first failure and asks the user for input, defeating "autonomous" mode. The user is interrupted for failures the framework wants batched.

**Without the log-and-continue posture**: failures are silent (continue without log), the human cannot triage at USER-TEST, and the framework loses its observability claim.

### How Common Is This Failure
Cascade-failure on flaky tests / missing dependencies is one of the most common autonomous-agent failure modes documented in the field. The framework's authors evidently saw this enough to elevate three lines of defence to mode-level rules.

### Model Specificity
General. Models that are "stubbornly helpful" (will keep retrying because they can't admit defeat) particularly affected — most recent Claude variants exhibit this. The retry-once rule constrains it explicitly.

## Layering

### Layer Depth
**Multi-layer**, and this is one of the framework's clearest examples of layered defence:

- **Layer 1 (this interception)**: bounded retry inside a single task
- **Layer 2**: every-5-tasks USER-TEST gate (forces human triage of accumulated `skip` log entries)
- **Layer 3**: `rollback.sh` (allows recovery to a known good checkpoint if the human determines the run has failed)
- **Layer 4**: `track-time.py` + `learn-accuracy.py` (estimates drift from skipped tasks feeds back into future task sizing)
- **Layer 5**: `execution-state.py` crash recovery (allows resume after process death)

Each layer guards a different failure mode of the layer below it. The retry-once rule is **first-order on the cascade failure**, but it is **layered with the USER-TEST gate** as the human-side fallback. The every-5-tasks cadence exists *because* the retry-once rule allows skip — the framework needed a periodic forcing function to surface accumulated skips.

### Related Interceptions
- `prd-taskmaster--failure-mode-countermeasure--rollback-backup-branch-before-reset` — recovery layer
- `prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection` — crash-recovery layer
- `prd-taskmaster--attention-director--mode-recommendation-context-mapping` — Step 11's mode picker is the front-of-pipeline that determines whether this interception even applies (Manual mode bypasses)
- `prd-taskmaster--priority-override--needs-work-soft-gate` — same fail-soft posture

### Guards Pattern
- `recovery` behavioral pattern (the explicit "what to do on failure" rule)
- `pipeline` organizational pattern — protects the pipeline from single-task cascades
- `cascade-model` threat-model — the framework explicitly models cascade failures and circuit-breaks them

### Based On Assumption
- `prd-taskmaster--threat-model--cascade-model-on-autonomous-execution`
- `prd-taskmaster--llm-behavior--retry-stubbornness-on-failures`
- `prd-taskmaster--user-interaction--batched-triage-at-checkpoints` — the framework assumes humans prefer batched triage at USER-TEST over real-time interrupts
- `prd-taskmaster--quality-theory--80-percent-task-completion-with-logged-failures-better-than-stuck`

## Effectiveness

### Evidence of Effectiveness
- **Bounded retry**: a hard limit (1) is unambiguous — no judgment required. Cannot be argued with.
- **Skip-and-log**: preserves observability without blocking.
- **Cadence-pairing**: the every-5-tasks USER-TEST is the framework's mechanism for surfacing accumulated skips. The two interceptions co-design.
- **Survived as the embedded execution prompt** even though the v3.0 SKILL.md proper dropped the explicit text — the rule lives in the execution-mode prompt that the agent consults during runs.
- **Calibrated severity**: "critical error" is the only escape hatch, requiring the agent to make a judgment call about severity rather than defaulting to "ask user".

### Potential Weaknesses
- **One retry may be too few or too many**: flaky network tests benefit from more retries; deterministic logic errors don't benefit from any retry. The fixed-1 rule is uncalibrated.
- **No retry-with-different-strategy**: the rule says retry, not retry-differently. The agent might run the exact same failing implementation twice and call that "retried".
- **"Critical error" is undefined**: the rule allows the agent to ask for input on "critical errors" but provides no definition. An LLM that wants to ask will rationalise any error as critical; one that doesn't will skip even genuine catastrophes.
- **Skipped tasks may have downstream dependencies**: if Task 7 is skipped and Task 12 depends on Task 7, Task 12 will fail. The framework's `if dependency missing: log and skip` rule generalises but does not handle transitive dependency cascades.
- **Full Autonomous mode's "auto-complete USER-TEST tasks"** (line 287 of v3.0 SKILL.md) bypasses the USER-TEST forcing function — this means in Full Autonomous mode, the retry-once-then-skip rule has no human safety net. The mode picker recommendation ("Trusted/time-critical: Full Autonomous") flags this as the highest-risk choice.
- **v3.0 codification dropped the explicit text from SKILL.md**: the rule survives in the embedded execution prompts (referenced but not inlined) — an agent that does not load the execution-mode template loses access to the rule.

### Comparable Approaches
- BMAD's `failure-mode-countermeasure--three-consecutive-failure-circuit-breaker` is a sibling pattern with looser threshold (3 vs 1).
- Get-Shit-Done has graduated retry with explicit escalation — more sophisticated than retry-once.
- OpenSpec lacks an autonomous execution mode and therefore lacks this interception class.
- Claude Code's worker-mode rules include similar bounded-retry principles.
- The pairing of "retry-once-then-skip" with "human-triage-at-checkpoint" is a particularly elegant cascade-prevention pattern — captured in the parent task's grading note as a "gold" example of layered interception.

## Layering Diagram

```
[ Task fails tests ]
    ↓
[ Layer 1: retry once ]
    ↓ still fails
[ log to progress.md + execution-state.json ]
    ↓
[ skip task, continue ]
    ↓ (accumulates over up to 5 tasks)
[ Layer 2: USER-TEST gate ]
    ↓ human triages accumulated skips
[ if systemic: human invokes rollback ]
    ↓
[ Layer 3: rollback.sh creates backup branch + git reset --hard checkpoint ]
    ↓
[ resume from checkpoint with adjusted estimate from learn-accuracy.py ]
```

This is the most layered defence in the framework. Each layer guards a different cascade-failure mode of the layer above.
