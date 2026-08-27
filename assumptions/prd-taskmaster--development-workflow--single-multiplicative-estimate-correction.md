# Assumption: Estimation Drift Is Recoverable via a Single Multiplicative Adjustment Factor

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/.taskmaster/scripts/learn-accuracy.py
- **Lines**: 38-67
- **Quote**:
> def analyze_task(self, task_id, estimated_minutes, actual_minutes):
>     accuracy = calculate_accuracy(estimated_minutes, actual_minutes)
>     entry = {
>         "task_id": task_id,
>         "estimated_minutes": estimated_minutes,
>         "actual_minutes": actual_minutes,
>         "accuracy_percent": accuracy,
>         "variance_percent": accuracy - 100
>     }
>     self.data["history"].append(entry)
>     ...
>     # Update adjustment factor
>     self.data["adjustment_factor"] = round(self.data["average_accuracy"] / 100, 2)
>     ...
>
> def get_adjusted_estimate(self, base_estimate_minutes):
>     """Apply learned adjustment to new estimate."""
>     adjusted = base_estimate_minutes * self.data["adjustment_factor"]

### Supporting Evidence
- **File**: prd-taskmaster/.taskmaster/scripts/learn-accuracy.py, Lines 71-72 — "❌ Need at least 3 completed tasks for accuracy analysis." — sample-size threshold of 3.
- **File**: prd-taskmaster/.taskmaster/scripts/learn-accuracy.py, Lines 78-79 — outliers detected at >50% variance: `outliers = [h for h in history if abs(h["variance_percent"]) > 50]`.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1056-1078 — full UX walkthrough: "Tasks Analyzed: 10 / Average Accuracy: 123% / Adjustment Factor: 1.23x / ⚠️ You're taking 23% longer than estimated. / Apply adjustment to remaining tasks?"
- **File**: prd-taskmaster/script.py:_SCRIPT_LEARN_ACCURACY, Lines 802-825 — embedded version is simpler still — just averages all completed durations and reports a single mean.

## The Assumption

PRD-Taskmaster's accuracy-learning system models estimation drift as a single multiplicative factor: `adjustment_factor = average_accuracy / 100`. If the user's tasks are running 23% over estimate on average, the factor is 1.23 and FUTURE estimates are scaled up uniformly. The script also uses 3+ tasks as the minimum sample size and >50% variance as the outlier threshold. Both numbers are uncalibrated.

## Why This Is an Assumption

This is a strong simplification of estimation behavior. Real estimation drift varies by (a) task type — testing tasks vs implementation vs deployment have different drift profiles, (b) phase — early-project tasks drift differently from late-project, (c) developer learning curve — drift improves with familiarity. A single multiplicative factor collapses all of this into one number. A framework with a finer model would (a) maintain per-task-type factors, (b) use a moving window rather than full-history average, (c) discount or weight outliers, (d) report variance/confidence rather than a point estimate.

## Implications

- The framework's accuracy report becomes self-defeating if a single huge outlier (a 5x-over task) skews the average — the next 10 tasks get up-adjusted on the basis of one misestimate.
- Outliers (>50% variance) are SHOWN in the report (learn-accuracy.py:104-107) but NOT excluded from the adjustment-factor calculation — a documentation gap.
- The threshold of 3 tasks for "we have enough data" is too low for stable statistics; the framework will start applying adjustments early and confidently.
- Two divergent implementations exist: the dogfood `.taskmaster/scripts/learn-accuracy.py` (113 lines, full adjustment-factor logic) vs the embedded `_SCRIPT_LEARN_ACCURACY` (29 lines, just mean/total reporting). The embedded one — what gets installed into NEW host projects — silently lacks the adjustment-factor feature.
- The script's narrative output ("You're taking 23% longer than estimated. Recommendation: Increase future estimates by 23%") frames the adjustment as user advice; the framework does NOT auto-apply.

## Dependencies and Conflicts

### Depends On
- Estimation drift is approximately proportional (not phase-dependent, not task-type-dependent).
- 3+ tasks is enough for a meaningful average.
- Outliers are reportable but their inclusion in the average is acceptable.
- The user reads the report and chooses whether to apply the adjustment.

### Conflicts With
- Multi-factor estimation models (per task type, per phase).
- Robust-statistics approaches (median, trimmed mean, MAD).
- Frameworks that auto-apply learned adjustments without asking.
- Frameworks that don't track estimation accuracy at all (assumes time tracking is unhelpful).

### Related Patterns
- Iterative-refinement loop: track-time → learn-accuracy → adjust → next tasks.
- Meta-feedback loop where the framework tunes itself based on its own measurements.

### Related Interceptions
- "Need at least 3 completed tasks" guard against premature adjustment.
- "Apply adjustment? 1. Yes / 2. No / 3. Manually review" — user-action gate (pre-codify only).

### Theory Linkage
- **error-theory** (architectural): estimation drift is a property to be learned, not a moral failing of the estimator.
- **quality-theory** (process-correct): the framework treats estimation calibration as a process metric, not a product outcome.
- **economic / effort-allocation**: the adjustment factor is the framework's primary feedback mechanism for re-allocating effort estimates over time.
