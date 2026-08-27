# Pattern: Four-Mode Autonomy Ladder

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory (the ladder itself); user-selected (the rung)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md
- **Lines**: 237-247
- **Quote**:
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
- `SKILL.md:269-292` — Execution Mode Rules section, defining concurrency limits per mode (Sequential: 1, Parallel: up to 3, Full Autonomous: up to 5, Manual: user-driven).
- `SKILL.md.pre-codify:803-848` — the prose-form ladder with explicit tradeoff phrasing:
  > *"Mode 3: Full Autonomous … Fastest execution. WARNING: Skips manual validation"*
  > *"Mode 1: Sequential to Checkpoint … Best for quality control. RECOMMENDED for first-time features"*
- `SKILL.md.pre-codify:1313-1319` — final-tips block makes the speed/quality tradeoff explicit per mode:
  > *"Sequential to Checkpoint: Quality-focused, stops for validation / Parallel to Checkpoint: Faster, stops at checkpoints / Full Autonomous: Maximum speed, skips validation / Manual Control: You decide every step"*
- `SKILL.md.pre-codify:1228-1233` — autonomous-execution rules (apply to Modes 1–3):
  > *"Do NOT ask user for input unless critical error / If task fails tests: retry once, then log and skip / If dependency missing: log and skip / Continue until USER-TEST-{N} reached"*

## Pattern Description

PRD-Taskmaster's most explicit economic interface is the four-rung ladder of execution autonomy presented at Step 11. Each rung offers a different balance of **speed vs. oversight vs. concurrency vs. validation density**, and the framework couples the user's choice with an AI-generated recommendation based on context (first-time / experienced / trusted / complex).

The four rungs and their economic positions:

| Mode | Concurrency | USER-TEST behavior | Speed | Oversight density | When recommended |
|---|---|---|---|---|---|
| **Manual Control** | User-controlled | Hard pause | Lowest (human-bottlenecked) | Per-task | Complex/learning |
| **Sequential to Checkpoint** | 1 task at a time | Hard pause every 5 tasks | Low | Per-task observation possible | First-time/critical |
| **Parallel to Checkpoint** | Up to 3 concurrent | Hard pause every 5 tasks | Medium | Per-checkpoint (every ~5 tasks) | Experienced/non-critical |
| **Full Autonomous** | Up to 5 concurrent | **Auto-completes** USER-TEST | Highest | Only at task-completion of all tasks | Trusted/time-critical |

The pattern has three structural features that make it economically interesting:

1. **The ladder is monotonic**: each rung trades exactly one increment of oversight for one increment of speed/concurrency. There are no rungs that improve both axes or that change a third axis.
2. **The recommendation is paired with the choice**: Step 11 instructs the agent to recommend a specific mode based on context, not to offer the choice neutrally. This is an attention-director — the framework assumes users cannot pick the right rung without help.
3. **Manual Control is presented as a peer to the autonomous modes**, not as the default. The default for a user who answers "Autonomous Execution" is Sequential, and Manual is positioned as a fallback for "complex/learning" contexts.

Across all four modes, certain rules persist (the "All Modes Include" block at `SKILL.md:261-268`): datetime tracking, progress logging, branch-per-task git policy, rollback on user request, state tracking. These are the **non-negotiable economic floor** — the ladder adjusts the ceiling, not the floor.

## Underlying Theory

The framework believes the optimal autonomy level **depends on three orthogonal factors**, and that users should declare them explicitly via mode choice rather than have the framework guess:

1. **Familiarity** (first-time vs. experienced): novelty needs more oversight.
2. **Criticality** (critical vs. non-critical): blast radius needs more oversight.
3. **Time pressure** (time-critical vs. quality-critical): when speed dominates, oversight is the lever to relax.

The recommendation logic encodes this: the four context categories ("first-time/critical", "experienced/non-critical", "trusted/time-critical", "complex/learning") are not orthogonal axes but bundled archetypes, suggesting the framework believes most real-world contexts cluster into these four shapes.

The Full Autonomous mode's auto-completion of USER-TEST tasks (`SKILL.md:287`) is the most economically aggressive choice the framework offers: it deliberately collapses a human-validation gate into an automated check, accepting the risk that the agent's self-assessment of test-passage is reliable. The mode's explicit warning ("Skips user validation" — `SKILL.md:240`) acknowledges this is a quality-for-speed trade.

The Manual Control mode is the framework's hedge against its own recommendations being wrong: when the user knows the situation is too complex for any heuristic to advise, they can opt out of all mode automation and drive task-by-task.

## Mechanism

### Structure

**Decision tree at Step 11:**

```
Step 10.5 complete → Step 11 prompt: "PRD and tasks ready. How to proceed?"
  ├── "Show TaskMaster Commands" (default) → exit skill, user runs Taskmaster directly
  └── "Autonomous Execution" → mode-selection sub-prompt
        ├── (AI recommends mode based on context: first-time/critical, etc.)
        └── User selects:
              ├── Sequential to Checkpoint → 1 task concurrent, USER-TEST hard-pause
              ├── Parallel to Checkpoint   → up to 3 concurrent, USER-TEST hard-pause
              ├── Full Autonomous          → up to 5 concurrent, USER-TEST auto-complete
              └── Manual Control           → user dispatches each task
```

The structural defaults form a graduated trust gradient:
- **Default top-level path**: Handoff to Taskmaster (most conservative — the skill exits).
- **Default autonomous mode**: Sequential ("recommended" tag in `SKILL.md:238`).
- **Recommended for first-time use**: Sequential.

### Enforcement

- **Mode selection is never automatic** — the user must choose. The framework provides a recommendation but does not act on it without confirmation. This makes the ladder a **declared-preference economic interface** rather than an inferred-preference one.
- **Mode rules are loaded as instructional context** at execution time — the skill emits the per-mode rule block (`SKILL.md:269-292`) once the mode is selected, and the agent is expected to follow them.
- **The "All Modes Include" rules are non-negotiable** (`SKILL.md:261-268`): even Full Autonomous mode must do datetime tracking, progress logging, branch-per-task discipline, and respect rollback commands.
- **Hard-pause enforcement at USER-TEST**: in Modes 1, 2, and 4, the agent is structurally prevented from continuing past a USER-TEST until the user types "passed" (template at `script.py:553`).

### Variations

- **Mode 3 (Full Autonomous) auto-completes USER-TEST**: the only mode where the every-5-tasks hard-pause is structurally replaced by automated test execution. This is the most aggressive economic position — it converts a human-oversight checkpoint into an automated-validation checkpoint.
- **Mode 4 (Manual Control)** is the inverse extreme: it doesn't just relax the every-5-tasks cadence, it inverts to per-task gating. Concurrency is whatever the user specifies via "parallel {id1,id2}" (`SKILL.md:292`).
- **Concurrency limits scale with mode** (1 → 3 → 5): the framework picked specific small integers, suggesting empirical calibration ("up to 3" and "up to 5" likely reflect observed merge-conflict rates and Taskmaster's tolerance for parallel work).

## Cross-References

### Relies On Assumptions
- **Users can self-assess context** along familiarity/criticality/time-pressure axes accurately.
- **The four bundled archetypes** (first-time/critical, experienced/non-critical, trusted/time-critical, complex/learning) cover most real situations.
- **Concurrency-3 and concurrency-5** are tractable for Taskmaster + Claude Code without coordination collapse (no formal proof; presumably empirical).
- **Auto-completed USER-TEST** in Full Autonomous mode produces validation comparable to (or at least not catastrophically worse than) human USER-TEST, when the user has chosen "trusted/time-critical".
- **Manual Control's per-task overhead** is acceptable to users in "complex/learning" contexts.

### Protected By Interceptions
- **Mode recommendation is forced output** (`SKILL.md:243` — "AI judgment: Recommend mode based on context"): the framework intercepts the agent's tendency to present neutral choices, requiring an opinionated recommendation.
- **Bounded auto-fix rule** (`SKILL.md.pre-codify:1230` — "If task fails tests: retry once, then log and skip"): caps the cost of any single autonomous task's failure mode, preventing the speed gain of Modes 2/3 from being eaten by retry cascades.
- **Rollback as universal escape hatch** (`SKILL.md:266`): every mode honors "rollback to task X", so the user can always exit a too-aggressive mode without losing prior work.

### Composes With Patterns
- **Fixed checkpoint cadence every five tasks** (`prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md`) — the USER-TEST hard-pause is what makes Modes 1 and 2 meaningfully different from Mode 3.
- **Bounded autofix retry-once-skip** (`prd-taskmaster--economic--bounded-autofix-retry-once-skip.md`) — the per-task error-handling discipline that Modes 1–3 share.
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — the autonomy ladder is only economically defensible if the spec is solid; the ladder offloads validation density to the spec phase.

### Instances Across Frameworks
- **Claude Code**: The autonomy mode spectrum (default / auto / plan / minimal / worker) is structurally similar but has more dimensions — Claude Code's modes adjust ambient feature loading, confirmation thresholds, and delegation behavior independently. PRD-Taskmaster's ladder is uni-dimensional (speed-for-oversight); Claude Code's is multi-dimensional.
- **BMAD**: Quick Flow / Full Lifecycle / One-Shot are *ceremony levels*, not autonomy levels — they adjust how much process to apply, not how much human oversight to require during execution.
- **Get-Shit-Done**: Has explicit "auto-mode" and "yolo mode" toggles that adjust safety behavior; conceptually closer to PRD-Taskmaster's Modes 2–3 than to BMAD's ceremony levels.
- **OpenSpec**: No comparable autonomy ladder — it relies on a single execution mode and selective parallelization.

### Theory Linkage
This is the framework's most explicit **autonomy-theory** instrument. PRD-Taskmaster sits between `constant-oversight` and `graduated-autonomy` on the spectrum: Mode 1 is constant-oversight (per-task or per-5-task observation), Mode 3 is graduated-autonomy (only-on-completion oversight), and the user picks the rung. The framework's choice to offer four modes rather than two reflects a belief that real-world autonomy needs more granularity than a binary toggle.

## Economic Attributes
- **Cost Tier**: variable by mode. Mode 1 (Sequential): high oversight cost, low merge-conflict risk, slow throughput. Mode 2 (Parallel): medium oversight cost, medium merge-conflict risk, ~3× throughput. Mode 3 (Full Autonomous): minimum oversight cost, ~5× throughput, validation entirely shifted to spec/automated tests. Mode 4 (Manual): lowest throughput, highest user attention cost, but maximum recoverability.
- **When to Skip**: The ladder itself is offered only if the user picks "Autonomous Execution" at Step 11. The default top-level choice is "Show TaskMaster Commands" — i.e., exit the skill and let the user drive Taskmaster directly. Choosing the handoff is the framework's recommendation when no mode fits.
- **Tradeoff**: Mode 1 buys quality and oversight at the cost of throughput; Mode 3 buys throughput at the cost of human-validation density (auto-completing USER-TEST is a meaningful concession). Mode 4 buys precision at the cost of forfeiting all autonomy gains. The ladder is monotonic on speed-vs-oversight, so each step up is a known trade — the framework refuses to offer modes that improve both axes simultaneously, presumably because no such mode exists.
