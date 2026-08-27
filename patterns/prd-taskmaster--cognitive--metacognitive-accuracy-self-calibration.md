# Pattern: Metacognitive Accuracy Self-Calibration

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: metacognition
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py`
- **Lines**: 38–67
- **Quote**:
> def analyze_task(self, task_id, estimated_minutes, actual_minutes):
>     """Analyze a single task's accuracy."""
>     accuracy = calculate_accuracy(estimated_minutes, actual_minutes)
>
>     entry = {
>         "task_id": task_id,
>         "estimated_minutes": estimated_minutes,
>         "actual_minutes": actual_minutes,
>         "accuracy_percent": accuracy,
>         "variance_percent": accuracy - 100
>     }
>     [...]
>     # Update adjustment factor
>     self.data["adjustment_factor"] = round(self.data["average_accuracy"] / 100, 2)
>
>     [...]
>
> def get_adjusted_estimate(self, base_estimate_minutes):
>     """Apply learned adjustment to new estimate."""
>     adjusted = base_estimate_minutes * self.data["adjustment_factor"]
>     return round(adjusted, 0)

### Additional Occurrences
- `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py:69–109` — `generate_report` method requires `tasks_analyzed >= 3`, identifies outliers >50% variance, recommends estimate adjustments.
- `prd-taskmaster/SKILL.md.pre-codify:1057–1080` — "After every 10 completed tasks (at USER-TEST checkpoints): run estimation accuracy analysis... Apply adjustment to remaining tasks?"
- `prd-taskmaster/.taskmaster/scripts/track-time.py:108–113` — `calculate_accuracy(estimated, actual)` is the primitive that feeds the learner.
- `prd-taskmaster/SKILL.md:264` — log-progress records "Duration" alongside the original estimate, providing the data trail.

## Pattern Description

After each task completes, the framework records `(estimated_minutes, actual_minutes)` and computes a per-task accuracy ratio. Once at least 3 tasks are analyzed, it computes a running `average_accuracy` and an `adjustment_factor = average_accuracy / 100`. Future estimates are scaled by this factor: a multiplicative correction term that the framework treats as the agent's *learned bias*.

At each USER-TEST checkpoint (every 5–10 tasks), the framework presents:
- The current adjustment factor.
- The recent task variances (last 10).
- Outlier tasks (>50% variance).
- A recommendation: "Reduce future estimates by N%" or "Increase future estimates by N%".
- A user choice: apply / keep / manual review.

This is metacognitive because the framework is reasoning about its own (and the agent's) estimation accuracy as data, then adjusting future plans based on that reasoning. The accuracy report literally surfaces "your estimates are accurate" / "you're taking N% longer than estimated" as a self-assessment.

## Underlying Theory

The framework's belief is that *estimation drift is recoverable via observation* — and that an LLM agent will systematically miscalibrate task duration in patterned ways (consistently optimistic, or consistently pessimistic, or domain-specifically wrong) that a single multiplicative correction can largely capture.

The choice of a single `adjustment_factor` (rather than per-category factors, per-size factors, or a regression model) reflects a simplicity-first stance: a multiplicative correction is interpretable, bounded, and applies uniformly. The 50% outlier flag is a robustness measure — outliers can warp the average if not surfaced separately.

The 3-task minimum is a sample-size heuristic: below 3, the variance is too high to extract signal. This is the framework's only explicit statistical assumption.

The metacognition lives outside the agent's working memory: it's persisted in `.taskmaster/reports/estimation-accuracy.json`, so it survives crashes and accumulates across sessions. The agent does not "remember" that it estimates short — the file does.

## Mechanism

### Structure
1. **Per-task observation**: `track-time.py start <task_id>` records start UTC; `track-time.py complete <task_id>` records end UTC and computes duration.
2. **Per-task analysis**: `learn-accuracy.py` (called via `AccuracyLearner.analyze_task`) appends `(task_id, estimated, actual, accuracy_pct, variance_pct)` to the history.
3. **Aggregate update**: `average_accuracy` = mean of all `accuracy_percent` entries; `adjustment_factor` = `average_accuracy / 100`.
4. **Checkpoint surfacing**: At every USER-TEST checkpoint (every 5 tasks; explicitly every 10 tasks per pre-codify), `generate_report()` prints the report, optionally with outlier table.
5. **User confirmation**: User picks "apply / keep / manual review".
6. **Future-task adjustment**: `get_adjusted_estimate(base)` applies the learned factor.

### Enforcement
- Soft. The skill body (`SKILL.md`) doesn't mandate that the agent must consult the accuracy report; the pre-codify version made this more explicit but compression dropped most of it.
- Structural enforcement comes from `track-time.py` being called as part of the standard execution-mode prelude (`SKILL.md:263`): timing data accumulates whether or not the agent reads it.
- The user surfaces the metacognitive output: the report's prose ("You're taking 23% longer than estimated") is human-readable, prompting human action even if the agent ignores it.

### Variations
- **Below threshold** (`tasks_analyzed < 3`): the report explicitly refuses to analyze ("❌ Need at least 3 completed tasks") — pattern only activates after evidence accumulates.
- **Within band** (90% ≤ accuracy ≤ 110%): no adjustment recommended — pattern includes a "you're calibrated" terminator.
- **Outliers** (variance > 50%): flagged separately so the multiplicative correction isn't dominated by anomalies.
- **Pre-codify cadence** ("every 10 tasks"): more sparing than the v3.0 implicit "every USER-TEST = every 5 tasks" cadence.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--estimation-bias-multiplicative` (expected): the LLM's estimation error is well-approximated by a single scalar correction, not a more complex function.
- `prd-taskmaster--agent-capability--state-persistence-across-sessions` (expected): `.taskmaster/reports/estimation-accuracy.json` survives session boundaries.
- `prd-taskmaster--development-workflow--time-is-the-relevant-quality-signal` (expected): duration drift is a useful signal about plan quality (debatable: a fast-finishing task may indicate skipped tests, not accurate planning).

### Protected By Interceptions
- Outlier flagging (>50% variance) — prevents the adjustment factor from being warped by single anomalous tasks.
- USER-TEST checkpoint cadence — surfaces the recalibration moment to the human, who can override.

### Composes With Patterns
- `prd-taskmaster--organizational--iterative-refinement-estimate-feedback` — the organizational pattern that this cognitive one realizes.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — accuracy data accumulates alongside progress.md and state files.
- `prd-taskmaster--cognitive--resource-estimation-task-count-formula` — initial estimates that get corrected.

### Instances Across Frameworks
- **BMAD**: no equivalent self-calibration loop; estimation is one-shot per sprint plan.
- **OpenSpec**: no time tracking; planning artifacts have no duration metadata.
- **Spec Kit**: no equivalent.
- **Get-Shit-Done**: closest analog is GSD's "developer behavioral profiling", but that profiles user habits rather than agent estimation accuracy.

### Theory Linkage
Implements an **error-theory** position with mixed orientation: the failure mode (estimation drift) is treated as *architectural* (a bias function) and corrected structurally (multiplicative scalar) rather than treated as *psychological* (the agent rationalizing its under-estimates). Distinct from frameworks that intercept estimation drift via prompt injection ("be honest about how long this will take") — PRD-Taskmaster relies on observation, not exhortation.

Also serves **externalization-theory** toward `prosthetic-cognition`: the metacognitive memory lives in a JSON file, not in the agent's working context.

## Economic Attributes
- **Cost Tier**: low — `track-time.py` is two cheap shell calls per task; `learn-accuracy.py` runs at checkpoint intervals.
- **When to Skip**: in Full Autonomous mode, the user-confirmation step is bypassed but the data still accumulates. Non-execution flows (PRD-only handoff to Taskmaster) skip the pattern entirely.
- **Tradeoff**: small ongoing tracking overhead in exchange for compounding estimate quality across the project. Limited by the simplicity of the model — won't catch domain-specific or task-shape-specific bias patterns.
