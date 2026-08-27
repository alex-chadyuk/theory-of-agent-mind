# Pattern: Self-Calibrating Estimation Feedback

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: effort-allocation (overhead invested for future return)
- **Rigidity**: mandatory (within autonomous execution); cadence hardcoded
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md.pre-codify
- **Lines**: 1043-1080
- **Quote**:
> ### Enhancement 3: Accuracy Learning System (B3)
>
> **Script: `.taskmaster/scripts/learn-accuracy.py`**
>
> **Trigger:** After every 10 completed tasks (at USER-TEST checkpoints)
>
> **Features:**
> - Tracks estimated vs actual time
> - Calculates average accuracy percentage
> - Generates adjustment factor
> - Recommends estimate adjustments
>
> [...]
>
> ⚠️  You're taking 23% longer than estimated.
>
> Apply adjustment to remaining tasks?
>   1. Yes, increase all future estimates by 23%
>   2. No, keep current estimates
>   3. Manually review

### Additional Occurrences
- `_SCRIPT_TRACK_TIME` (embedded in `script.py`) — UTC timestamps on every `start` / `complete` event for every task and subtask. The data source for the calibration loop.
- `SKILL.md:263` — "DateTime tracking: `python3 .taskmaster/scripts/track-time.py start|complete <task_id> [subtask_id]`" — applied across all execution modes.
- `SKILL.md:267` — "State tracking: `python3 .taskmaster/scripts/execution-state.py start|complete|checkpoint <task_id>`" — the second persistence layer.
- `_SCRIPT_LEARN_ACCURACY` (embedded in `script.py`, ~113 lines materialized as `.taskmaster/scripts/learn-accuracy.py`) — the analyzer that consumes the time-tracking data and produces the `adjustment_factor`.
- `script.py:cmd_log_progress` — appends per-task entries to `.taskmaster/docs/progress.md` including duration estimated vs actual. The third persistence layer (human-readable).
- The framework report (`frameworks/prd-taskmaster.md:39`) frames this as a Theory of Agent Success element: *"Time and accuracy data feed back into estimation — UTC timestamps on every start/complete event (`track-time.py`); after 10 completed tasks, `learn-accuracy.py` proposes an estimate multiplier."*

## Pattern Description

PRD-Taskmaster invests in a **self-calibrating estimation feedback loop**: it pays an ongoing per-task overhead to track estimated-vs-actual durations, then periodically (every 10 tasks) computes an `adjustment_factor` that scales remaining estimates. The user is asked whether to apply the adjustment.

The structural cost-benefit:

**Per-task cost** (always-on across all execution modes):
- Two `track-time.py` invocations per task (start + complete).
- Two `track-time.py` invocations per subtask (start + complete).
- One `execution-state.py` update per task.
- One `script.py log-progress` invocation per task.

**Per-checkpoint cost** (every 10 completed tasks):
- One `learn-accuracy.py` invocation that reads accumulated tracking data, computes average accuracy and an adjustment factor, and presents three options to the user.

**Return on investment:**
- For projects with ≥3 tasks (the script's analysis floor), the adjustment factor identifies systematic estimation drift (e.g., "you're taking 23% longer than estimated") and offers a one-click recalibration ("increase all future estimates by 23%").
- The data persists across crashes and rollbacks (it's in `.taskmaster/state/`), so calibration value survives interruptions.

The pattern is economically interesting because it **invests in measurement before the measurement pays off**. For the first 10 tasks, the time-tracking overhead has no analytical use. The framework's commitment to running the tracking from task 1 implies a belief that the calibration value *will* be realized over the project's lifetime, and that the per-task overhead is small enough to justify upfront investment.

## Underlying Theory

The framework believes **estimation is systematically biased, not randomly noisy** — i.e., agent (and human) estimates have a consistent direction (usually optimistic) that can be corrected with a single multiplicative factor. Three sub-beliefs operate:

1. **A scalar `adjustment_factor` is sufficient**: the framework does not propose a per-task-type adjustment, a complexity-stratified adjustment, or a task-graph-aware adjustment. It assumes a single multiplier captures most of the recoverable bias.
2. **Bias is recoverable mid-project**: applying the factor to remaining tasks (rather than just reporting on past tasks) is positive-EV. This requires assuming bias is stable across the project's life.
3. **3+ tasks suffice for analysis** (per the embedded script's threshold): the framework is willing to make calibration decisions on small samples, accepting the variance for the value of early correction.

The choice to **ask the user** ("Apply adjustment to remaining tasks?" with three options) rather than auto-applying reveals a fourth belief: estimation calibration is a high-leverage decision that warrants human judgment. The framework does not trust its own calibration math enough to auto-apply.

The choice to make this **always-on** (across all four execution modes, not just an opt-in) reveals a fifth belief: the per-task overhead is small enough that the calibration option should always be available, even for projects that turn out to be short.

## Mechanism

### Structure

**Three-layer persistence:**

| Layer | Mechanism | Granularity | Purpose |
|---|---|---|---|
| Time tracking | `track-time.py start/complete` (UTC timestamps) | Per task + per subtask | Raw data for analysis |
| State tracking | `execution-state.py start/complete/checkpoint` | Per task | Crash recovery + completion record |
| Progress log | `script.py log-progress --task-id ... --duration ...` | Per task | Human-readable history |

**Periodic analysis:**

```
Every 10 completed tasks (at USER-TEST checkpoints):
  learn-accuracy.py reads tracking data
  computes average_accuracy = sum(actual / estimated) / N
  computes adjustment_factor = average_accuracy
  presents user with options:
    1. Apply adjustment to remaining tasks
    2. Keep current estimates
    3. Manually review
```

**Outlier handling:**
- The framework report (line 24) notes the script "explicitly flags >50% variance as outliers". Outliers are surfaced separately rather than being averaged into the adjustment factor.

### Enforcement

- **Always-on across modes**: `SKILL.md:261-268` ("All Modes Include") makes datetime tracking and state tracking mandatory regardless of execution mode.
- **Cadence hardcoded** in the embedded script: every 10 tasks. Not configurable.
- **Three-option user prompt**: hardcoded in the script's output. Cannot be auto-applied without user consent.
- **Persistence in `.taskmaster/state/`**: state.json files are gitignored (per `.gitignore`), so calibration data is local-only and persists across sessions but does not pollute commits.

### Variations

- **Mode 3 (Full Autonomous)** auto-completes USER-TEST. Whether `learn-accuracy.py` still runs in this mode is implicit — the cadence is "every 10 tasks at USER-TEST", and Mode 3 visits USER-TEST tasks but doesn't pause. Likely the script runs but its three-option prompt has no human to answer.
- **Two implementations exist**: the in-`script.py` `_SCRIPT_LEARN_ACCURACY` version (canonical, materialized into new host projects) and the older `.taskmaster/scripts/learn-accuracy.py` version (the framework's self-application from a previous version). Phase 1 noted these have schema differences; the embedded version is authoritative.
- **No cross-project calibration**: the adjustment factor is per-project (lives in `.taskmaster/state/`). The framework does not pool data across projects to seed a global prior.

## Cross-References

### Relies On Assumptions
- **Estimation bias is multiplicative and approximately constant** across a project's task population.
- **3+ tasks suffice** for a meaningful calibration signal.
- **Per-task time-tracking overhead is small** relative to task work.
- **Users can judge** whether to apply, reject, or manually review the calibration.
- **Outliers (>50% variance) are distinguishable** from legitimate signal.

### Protected By Interceptions
- **Three-option prompt** prevents auto-applied recalibration that might over-correct on small samples.
- **Outlier flagging** (>50% variance) prevents anomalous tasks from skewing the multiplier.
- **State persistence in gitignored files** prevents calibration data from polluting project history.

### Composes With Patterns
- **Fixed checkpoint cadence every five tasks** (`prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md`) — the every-10-tasks accuracy analysis rides on the every-5 USER-TEST cadence at half rate.
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — the calibration loop is part of Layer 3, providing meta-verification that estimation premises are valid.
- **Bounded auto-fix retry-once-skip** (`prd-taskmaster--economic--bounded-autofix-retry-once-skip.md`) — both patterns share the principle of paying small ongoing overhead to bound a tail risk (one is overhead-for-calibration, the other is overhead-for-bounded-failure).

### Instances Across Frameworks
- **No close peer instance**: most analyzed frameworks (BMAD, Spec Kit, OpenSpec, Superpowers, Get-Shit-Done) do not include explicit estimation-calibration loops. Claude Code does not have one either.
- **The pattern is somewhat unique to PRD-Taskmaster**, possibly because it's one of the few frameworks that ships explicit time-tracking infrastructure.
- The closest analog is Taskmaster MCP itself (the upstream tool PRD-Taskmaster wraps), which has built-in time tracking. PRD-Taskmaster adds the calibration-feedback layer on top.

### Theory Linkage
This pattern serves the framework's **quality-theory** (process-correctness includes accurate estimation) and **autonomy-theory** (autonomous modes need calibrated estimates to make good time-tradeoff decisions). It also reflects an **error-theory** position: estimation errors are predictable enough to be corrected systemically rather than catastrophic enough to require avoidance.

The pattern reveals one of PRD-Taskmaster's distinctive economic commitments: **measurement infrastructure is worth its overhead** even before the measurement pays analytical dividends. This is the inverse of frameworks that strip telemetry to minimize per-task overhead.

## Economic Attributes
- **Cost Tier**: medium ongoing cost (per-task time tracking + state tracking + progress logging on every task), low periodic cost (every-10-tasks analysis is fast Python).
- **When to Skip**: The framework does not offer a skip path. The closest concession is that the calibration prompt has option 2 ("Keep current estimates"), which lets the user ignore the recommendation while still paying the tracking cost.
- **Tradeoff**: Buys (1) systematic correction of estimation bias on long projects, (2) a crash-recovery substrate (the same data that feeds calibration also feeds resume-from-state), (3) human-readable history of project velocity. Sacrifices (1) per-task speed (every task pays a small tracking overhead), (2) implementation simplicity (5 separate scripts to maintain), (3) optionality (always-on, even for short throwaway projects). Reveals an authorial belief that **measurement infrastructure is load-bearing**: the tracking exists not just for the calibration loop but as the substrate for crash recovery, rollback, and progress visibility — i.e., it pays for itself across multiple uses.
