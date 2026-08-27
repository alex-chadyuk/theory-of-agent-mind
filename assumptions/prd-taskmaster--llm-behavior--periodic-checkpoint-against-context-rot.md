# Assumption: Long Autonomous Runs Drift; Inject Human Checkpoints Every 5 Tasks

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 514-563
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
>             ...

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 38, 191-202 — "**User Testing Checkpoints**: Every 5 tasks"; gen-test-tasks runs at Step 9 unconditionally.
- **File**: prd-taskmaster/script.py, Lines 532-554 — USER-TEST template includes "Manual testing of functionality from Tasks {start} to {end}", "Verify no regressions in existing features", "If Tests Fail: ... Do NOT continue to next tasks until fixed".
- **File**: prd-taskmaster/SKILL.md, Lines 277-278 — Sequential mode rule: "Stop at next USER-TEST for user validation".
- **File**: prd-taskmaster/.taskmaster/scripts/learn-accuracy.py, Line 71 — accuracy analysis runs only after >= 3 completed tasks; the cadence of self-correction is hardcoded similarly.

## The Assumption

PRD-Taskmaster assumes long autonomous runs accumulate latent failures (drift, context rot, accumulated misunderstandings, silently-skipped tasks) and that human re-engagement every 5 tasks is the right cadence to catch them. The number 5 is hardcoded; there is no setting for "every 3 tasks for critical work" or "every 10 for routine". The 5-task window IS the framework's bet on how long an LLM can autonomously run before its outputs need human check.

## Why This Is an Assumption

This is a specific empirical claim about LLM degradation over a task-count window. Other frameworks pick different cadences: BMAD halt-at-menus on every step (constant oversight), spec-kit doesn't have task-count gates (artifact-based gates instead), get-shit-done varies by stage. The "5" is not derived from any stated experiment — it is asserted. A framework that did not make this assumption might either (a) have no periodic gate (autonomy until failure), or (b) have a continuous gate (every task), or (c) have a content-driven gate (every phase boundary, every dependency cluster).

## Implications

- A 40-task PRD ships with 8 USER-TEST checkpoints — adding 8 to the total task count (script.py:514-563 shows `final_total = total + len(tasks)`).
- The checkpoint cadence is the framework's primary defense against silent-skip cascades (per the retry-once-then-skip rule). Skipped tasks in a 5-task window are visible to the human at USER-TEST time.
- "Full Autonomous" mode AUTO-COMPLETES USER-TESTs (SKILL.md:287) — i.e. the framework permits the user to disable its own primary failure-detection mechanism, while warning that this "Skips user validation".
- The 5-task window assumes work is task-count-shaped, not time-shaped. A 5-task window of trivial config edits is different from 5 tasks of heavy migration work, but the cadence treats them identically.
- The USER-TEST template (script.py:532-554) is generic boilerplate ("Test each requirement covered in Tasks {start}-{end}") — the user must do real validation work, the framework only schedules the gate.

## Dependencies and Conflicts

### Depends On
- LLM degradation (drift, context rot, accumulated errors) increases monotonically with task count.
- A 5-task window is short enough to catch failures but long enough to be productive.
- The user has the time and attention to do real validation at each gate.
- "Stop at next USER-TEST" is faithfully observed by the agent in Sequential / Parallel modes.

### Conflicts With
- Frameworks with constant per-step oversight (BMAD).
- Frameworks with content-driven gates (phase / artifact boundaries) rather than count-driven.
- Configurable-cadence frameworks where the user can dial the trade-off.

### Related Patterns
- USER-TEST insertion as `organizational/review-gate` pattern.
- Periodic-checkpoint-against-drift as an `economic/automation-boundary` choice (5-task autonomy unit).
- 4-mode autonomy ladder; only Full Autonomous bypasses USER-TESTs.

### Related Interceptions
- "Stop at next USER-TEST" rule as attention-director.
- "Type 'passed' to continue" as user-action-gate.
- "If Tests Fail: ... Do NOT continue to next tasks until fixed" — a cascade-stopper at the human side.

### Theory Linkage
- **error-theory** (architectural with periodic recovery): the framework treats long-run drift as an architectural failure of LLM context, not as a per-task psychological lapse — and uses cadence-based recovery.
- **autonomy-theory** (graduated-autonomy with periodic gates): the cadence IS the autonomy boundary.
- **llm-behavior / degradation-profile**: the framework explicitly models capability as decaying with task count — implicitly endorsing context-rot theory.
