# Pattern: Fixed Checkpoint Cadence Every Five Tasks

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory (cadence hardcoded; checkpoint behavior varies by execution mode)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: script.py
- **Lines**: 514-555
- **Quote**:
> ```python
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
>             ...
>         })
> ```

### Additional Occurrences
- `SKILL.md:38` — declared as a Core Principle: "**User Testing Checkpoints**: Every 5 tasks".
- `SKILL.md:191-202` (Step 9): "**Insert User Test Tasks** ... Returns array of USER-TEST task definitions". The cadence is hardcoded by `cmd_gen_test_tasks`.
- `SKILL.md.pre-codify:522-529`: "For every 5 tasks: ... TASK-006 to TASK-010 → Insert USER-TEST-2 after TASK-010".
- USER-TEST templates include hard-stop instruction (`script.py:551-554`):
  > *"3. Do NOT continue to next tasks until fixed / ## When Complete / Type 'passed' to continue to next tasks."*
- `SKILL.md.pre-codify:1228-1248` — autonomous-execution rules end with "Continue until USER-TEST-{N} reached", making the cadence the structural pause point for all autonomous modes.
- `SKILL.md.pre-codify:1043-1080` — accuracy learning runs at every USER-TEST (so every 10 implementation tasks) — riding on the same cadence.
- `SKILL.md.pre-codify:1086-1128` — security-audit runs once "Before final USER-TEST checkpoint" — leveraging the cadence as a phase marker.
- The same `cmd_calc_tasks` formula constrains task counts to `[10, 40]` (`script.py:504`), guaranteeing **at least 2 USER-TESTs and at most 8 USER-TESTs per project**.

## Pattern Description

PRD-Taskmaster forces a human-validation checkpoint after every 5 implementation tasks. The cadence is hardcoded — neither the user nor the agent can adjust it. Combined with the `numTasks` formula's [10, 40] clamp, this guarantees:

- A minimum of **2 USER-TEST checkpoints** per project (10 / 5 = 2).
- A maximum of **8 USER-TEST checkpoints** per project (40 / 5 = 8).
- USER-TEST density of exactly **20% of tasks** (1 USER-TEST per 5 implementation tasks → 1 in 6 of total tasks).

The pattern is not just a reminder — USER-TEST is materialized as **real task entries in Taskmaster** via `mcp__task-master-ai__add_task` (or CLI equivalent), with explicit `dependencies=[end]` and `priority=high`. They are work items the agent must visit, not optional advisory pauses.

The economic structure has three layers:

1. **Cadence is fixed** (every 5). The framework does not allow density variation based on task complexity, novelty, or risk.
2. **Checkpoint behavior varies by execution mode** (the autonomy ladder):
   - Mode 1 (Sequential): hard pause, user must type "passed" to continue.
   - Mode 2 (Parallel): hard pause, same as Sequential.
   - Mode 4 (Manual): pause is moot — user is dispatching tasks anyway.
   - Mode 3 (Full Autonomous): **auto-completes USER-TEST** (`SKILL.md:287` — "Auto-complete USER-TEST tasks"). The cadence is preserved but the human gate is replaced by automated test execution.
3. **Other periodic activities ride on this cadence**:
   - Accuracy-learning analysis runs at every USER-TEST (so every 10 implementation tasks, since 2 USER-TESTs = 10 tasks).
   - Security-audit runs once before the *final* USER-TEST.
   - Progress-log entries accumulate per task and are reviewed at USER-TEST.

The cadence is **the framework's primary checkpoint distribution lever**. By fixing it at 5, the framework declares: "20% checkpoint density at strategic gates is the right answer for the kinds of features this skill targets."

## Underlying Theory

The framework believes **drift accumulates at a roughly fixed rate per task**, regardless of task content, and that 5 tasks is the empirical sweet spot before drift exceeds the cost of pausing. Three sub-beliefs underwrite this:

1. **Per-task drift is approximately uniform**: a task that touches authentication is no more drift-prone than a task that touches a UI component. If drift were content-dependent, the cadence would need to be content-dependent, but it isn't.
2. **5 is large enough to amortize the user-attention cost** of validation. Pausing every 1 or 2 tasks would burden the user; pausing every 10+ tasks would let drift compound too far.
3. **Pausing is sufficient to catch drift** — i.e., a human reviewer can effectively validate 5 tasks' worth of work in one sitting. This bounds the validation cognitive load to "5 tasks worth of changes".

The framework's choice to make Mode 3 auto-complete USER-TEST (rather than skipping the checkpoint) reveals a **separate** belief: even when human validation is foregone, the cadence is still useful as a *natural pause point* for automated checks, accuracy analysis, and security audit. The cadence is structural; the human-validation behavior is a separate dial.

The hardcoding is itself an economic statement: the framework does not trust users (or agents) to pick a good cadence. Compare to `templates/CLAUDE.md.template`'s parametric thoroughness levels for Explore agent ("quick / medium / very thorough") — those *are* configurable. The framework's choice to hardcode here reflects a higher-confidence belief about the right answer.

## Mechanism

### Structure

**At Step 9** (after task generation in Step 8):

```
cmd_gen_test_tasks(total=N) →
  for i in range(5, N+1, 5):
    insert USER-TEST-{i/5} after task {i}, covering tasks {i-4..i}
```

**Per-USER-TEST task structure** (template at `script.py:532-554`):
- Title: "User Validation Checkpoint {N}"
- Description: "Manually test functionality from Tasks {start} to {end}"
- Dependencies: `[end]` — the last implementation task in the group.
- Priority: `high`.
- Body checklist:
  - "Test each requirement covered in Tasks {start}-{end}"
  - "Test integration between components"
  - "Verify no regressions in existing features"
  - Acceptance: "All functionality tests pass / No critical bugs found / Performance meets targets".
  - "If Tests Fail" instructions: document, create fix tasks, do NOT continue.
  - Completion: "Type 'passed' to continue to next tasks."

### Enforcement

- **Materialized as real Taskmaster tasks** with high priority and explicit dependencies — they are not optional reminders.
- **Hardcoded cadence**: `range(5, total + 1, 5)` is not parameterized. No CLI flag like `--cadence` exists.
- **Hard pause language** in the template body: "Do NOT continue to next tasks until fixed."
- **Mode 3 explicit override**: `SKILL.md:287` — "Auto-complete USER-TEST tasks" — the framework names the only path that bypasses the human gate, making it explicit rather than implicit.

### Variations

- **Mode 3 auto-completes** USER-TEST (the cadence is preserved as a phase marker but the human gate is automated).
- **Other modes preserve human gate** — Modes 1, 2, and 4 all wait for "passed" or equivalent user signal.
- **Accuracy-learning rides on cadence** but at half-rate (every 2 USER-TESTs = every 10 tasks, per `SKILL.md.pre-codify:1047`).
- **Security-audit rides on cadence** but only once (before the *final* USER-TEST, per `SKILL.md.pre-codify:1090`).
- **No cadence variation by complexity**: a 10-task project gets 2 USER-TESTs; a 40-task project gets 8. Density is constant.

## Cross-References

### Relies On Assumptions
- **Per-task drift rate is approximately uniform** — task content does not affect drift accumulation rate enough to warrant content-aware cadencing.
- **5 tasks ≈ user's review unit** — humans can effectively review 5 tasks' worth of changes in one validation pass.
- **High-priority Taskmaster tasks will not be skipped or reordered** — the framework's enforcement leans on Taskmaster's task-priority semantics.
- **Mode 3 users have functional automated test suites** — auto-completing USER-TEST is only safe if `passing tests` is a meaningful signal.

### Protected By Interceptions
- **"Do NOT continue to next tasks until fixed"** in the USER-TEST template body — direct interception of the agent's possible attempt to continue past a failing checkpoint.
- **"Continue until USER-TEST-{N} reached"** in autonomous-execution rules (`SKILL.md.pre-codify:1232`) — explicit framing of USER-TEST as the autonomous stopping point.
- **Mode 3's explicit "Skips user validation" warning** (`SKILL.md.pre-codify:821`) — surfaces the only exception so users opt into it knowingly.

### Composes With Patterns
- **Four-mode autonomy ladder** (`prd-taskmaster--economic--four-mode-autonomy-ladder.md`) — the cadence's behavior is mode-dependent (auto-complete vs. hard-pause).
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — Layer 3 is built on this cadence.
- **Self-calibrating estimation feedback** (`prd-taskmaster--economic--self-calibrating-estimation-feedback.md`) — accuracy-learning rides on the same cadence at half-rate.

### Instances Across Frameworks
- **BMAD's checkpoint distribution** (`bmad--economic--checkpoint-distribution-asymmetry.md`) places checkpoints at *phase boundaries*, not at fixed task counts. PRD-Taskmaster is more mechanical/regular.
- **Get-Shit-Done's plan-check-replan** runs at every plan boundary (every 2–3 tasks) — denser than PRD-Taskmaster's every-5.
- **Claude Code's autonomy modes** do not use task-count cadence; oversight density is mode-dependent but not periodic.
- **Spec Kit / OpenSpec** rely on artifact-graph completion as the gate signal, not periodic cadence.

### Theory Linkage
This is PRD-Taskmaster's most explicit **autonomy-theory** structural mechanism. It declares a fixed checkpoint density (20% of work) and a fixed cadence (every 5), positioning the framework toward `constant-oversight` more than `graduated-autonomy` — the cadence applies regardless of agent track record, task novelty, or user trust level. Mode 3's auto-complete is the framework's only graduated-autonomy concession.

## Economic Attributes
- **Cost Tier**: medium-high. ~20% of generated tasks are USER-TEST work items. Each USER-TEST costs the user roughly the time to manually verify 5 tasks' worth of changes (varies — could be 5 minutes for trivial tasks, an hour for complex ones).
- **When to Skip**: Only Mode 3 (Full Autonomous) auto-completes USER-TEST. The cadence itself is never skipped. Within a USER-TEST, users can type "passed" without rigorous testing — but this is user behavior, not a framework concession.
- **Tradeoff**: The fixed cadence buys predictable human-validation density and natural integration points for accuracy-learning and security-audit. It sacrifices adaptivity — high-risk tasks get the same checkpoint treatment as low-risk ones, and the cadence cannot increase density when drift is suspected. Reveals an authorial preference for *predictable rhythm* over *risk-adaptive checkpointing*: the framework would rather over-checkpoint a low-risk batch than under-checkpoint a high-risk one.
