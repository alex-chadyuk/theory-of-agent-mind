# Pattern: Iterative Refinement via Estimate-Actual Feedback Loop

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py`
- **Lines**: 13–67
- **Quote**:
> class AccuracyLearner:
>     def __init__(self):
>         self.reports_dir = Path(".taskmaster/reports")
>         [...]
>         self.accuracy_file = self.reports_dir / "estimation-accuracy.json"
>         [...]
>     def analyze_task(self, task_id, estimated_minutes, actual_minutes):
>         [...]
>         self.data["history"].append(entry)
>         self.data["tasks_analyzed"] += 1
>         [...]
>         self.data["adjustment_factor"] = round(self.data["average_accuracy"] / 100, 2)
>         self.save_accuracy_data()
>         [...]
>     def get_adjusted_estimate(self, base_estimate_minutes):
>         """Apply learned adjustment to new estimate."""
>         adjusted = base_estimate_minutes * self.data["adjustment_factor"]
>         return round(adjusted, 0)

### Additional Occurrences
- `prd-taskmaster/.taskmaster/scripts/track-time.py` — produces the `(estimated, actual)` pairs that the learner consumes.
- `prd-taskmaster/SKILL.md.pre-codify:1057–1080` — full feedback loop description: trigger every 10 tasks at USER-TEST checkpoints, present report to user, ask whether to apply adjustment.
- `prd-taskmaster/SKILL.md:264` — `log-progress` records duration alongside the original estimate, providing the data trail.
- `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py:69–109` — `generate_report` surfaces outliers, recent tasks, recommendations.

## Pattern Description

The framework runs a **closed feedback loop** that observes per-task estimates vs. actuals and uses the observed bias to refine future estimates. The loop has four phases:

1. **Observation**: `track-time.py` records `start_time`, `end_time`, `duration` per task. Each task's `(estimated_minutes, actual_minutes)` pair is appended to `estimation-accuracy.json`.
2. **Analysis**: after ≥3 tasks, `learn-accuracy.py` computes `average_accuracy = mean(actual/estimated × 100)` and `adjustment_factor = average_accuracy / 100`.
3. **Surfacing**: at every USER-TEST checkpoint (every 5–10 tasks), `generate_report()` prints recent variances, outliers, and a recommendation ("Reduce future estimates by N%" or "Increase by N%").
4. **Application**: user picks "apply / keep / manual review"; if applied, `get_adjusted_estimate(base)` scales remaining task estimates.

The loop is **persistent**: `estimation-accuracy.json` lives in `.taskmaster/reports/`, so it accumulates across sessions and survives crashes. The state is the loop's memory.

The pattern is iterative in the sense that each USER-TEST checkpoint is a refinement opportunity. The adjustment_factor is updated continuously (after each task analyze call), but only surfaces and acts at checkpoints. This separates *data accumulation* from *plan revision*.

A subtler iterative-refinement instance lives in the validation-then-fix flow at Step 7: warnings trigger 3-option handling (proceed / auto-fix / manual fix), and the chosen path can loop back to Step 6 (re-generate PRD) before re-running Step 7. The framework allows iterative PRD improvement, though it doesn't enforce it.

## Underlying Theory

The framework's belief is that estimation is recoverable through observation: agents (and humans) miscalibrate in patterned ways that a single multiplicative correction captures. The loop assumes the patterned bias is *stable* — meaning the same multiplier applies across tasks of similar complexity within a project.

Three sub-beliefs:

1. **Bias is multiplicative, not additive**: the framework chooses `adjusted = base × factor`, not `adjusted = base + offset`. This implies the agent over- or under-estimates by a *percentage*, not a constant. Empirically defensible for software work where larger tasks have proportionally larger error.

2. **Three observations is enough to start**: `tasks_analyzed >= 3` gates report generation. Below 3, variance is too high to extract signal.

3. **Outliers should be surfaced separately, not absorbed**: tasks with >50% variance are flagged in the report so they don't warp the average. The framework's statistical sophistication ends here — there's no median, no robust regression, no bucketing by task type.

The iterative loop refines estimates *during* the project rather than *between* projects. The framework explicitly chooses in-flight refinement: by the time the project ends, the adjustment factor has converged on the true bias, and remaining tasks are estimated more accurately.

The split between observation (per-task) and surfacing (per-checkpoint) reflects a UX belief: users don't want estimate revision after every task; they want it at natural decision points where they're already engaged. The 5–10 task cadence (USER-TEST aligned) is the chosen rhythm.

## Mechanism

### Structure
1. **Per-task observation**:
   - Pre-task: `track-time.py start <task_id>` → records UTC start.
   - Pre-task: agent generates `estimated_minutes` (from PRD task hints or analogical pattern + adjustment_factor).
   - Post-task: `track-time.py complete <task_id>` → records UTC end, computes duration.
   - `analyze_task(task_id, estimated, actual)` → appends entry, updates `average_accuracy`, updates `adjustment_factor`.
2. **Checkpoint surfacing** (every 5–10 tasks, at USER-TEST):
   - `generate_report()` prints history, outliers, recommendation.
   - User chooses: apply / keep / manual review.
3. **Application**:
   - `get_adjusted_estimate(base_estimate)` scales by `adjustment_factor`.
   - Remaining tasks are re-estimated.
4. **Persistence**: `estimation-accuracy.json` survives sessions; `adjustment_factor` carries across crashes.

### Enforcement
- **Mandatory data collection**: `track-time.py start|complete` is part of every execution mode's "All Modes Include" section. The data accumulates whether or not anyone reads it.
- **Soft surfacing**: the agent is expected to run `learn-accuracy.py` at USER-TEST checkpoints (per `SKILL.md.pre-codify:1057`); the codified `SKILL.md` (v3.0) is less explicit about cadence — surfacing is now an implicit responsibility.
- **No structural enforcement on application**: the user chooses to apply or not. The framework collects evidence and recommends; the user decides.

### Variations
- **Below threshold** (`tasks_analyzed < 3`): report refuses to analyze; loop is dormant.
- **Within band** (90% ≤ accuracy ≤ 110%): no adjustment recommended; loop is silent.
- **Outliers** (>50% variance): flagged separately, not absorbed.
- **Pre-codify cadence** (every 10 tasks): more sparing than the v3.0 implicit per-USER-TEST cadence.
- **Step 7 PRD warning loop**: validation warnings → fix → re-validate. Different artifact, same iterative-refinement shape.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--estimation-bias-multiplicative` (expected): single scalar correction is approximately right.
- `prd-taskmaster--agent-capability--state-persistence-across-sessions` (expected): JSON state survives.
- `prd-taskmaster--development-workflow--in-flight-refinement-acceptable` (expected): users accept that estimates change mid-project.
- `prd-taskmaster--user-interaction--available-at-checkpoints` (expected): user is reachable at USER-TEST cadence.

### Protected By Interceptions
- Outlier flagging (>50% variance) — `failure-mode-countermeasure` against single-anomaly warping.
- 3-task minimum — `behavioral-guardrail` against acting on noise.
- Per-checkpoint surfacing rather than continuous — `attention-director` toward batched human review.

### Composes With Patterns
- `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration` — the cognitive realization.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — the persistence mechanism.
- `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints` — surfacing cadence.
- `prd-taskmaster--cognitive--resource-estimation-task-count-formula` — the cold-start estimate that the loop refines.

### Instances Across Frameworks
- **BMAD**: no per-task estimation refinement; sprint-level retrospectives instead.
- **OpenSpec**: no time tracking; no estimation feedback loop.
- **Spec Kit**: no equivalent.
- **Claude Code**: harness-level token-cost feedback; closest analog at a different granularity.

### Theory Linkage
Implements an **error-theory** position with `architectural` orientation: estimation drift is treated as a recoverable bias function, not a behavioral problem. The framework's correction is a structural multiplier, not a behavioral exhortation.

Also implements **externalization-theory** toward `prosthetic-cognition`: the loop's memory lives in JSON files, not in agent context. The agent does not "remember" its bias — the file does.

## Economic Attributes
- **Cost Tier**: low — `track-time.py` is two cheap shell calls per task; learner runs at checkpoint intervals.
- **When to Skip**: in handoff-only flows (no autonomous execution), the loop never runs because no actuals exist.
- **Tradeoff**: small ongoing tracking overhead in exchange for compounding estimate quality. Limited by the simplicity of the model — won't catch domain-specific or task-shape-specific bias patterns. The framework explicitly chooses simple-and-applied over sophisticated-and-unused.
