# Theory: Graduated Autonomy with a Hardcoded Cadence Floor

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: autonomy-theory
- **Spectrum Position**: graduated-autonomy with a hardcoded floor (every-5-tasks USER-TEST cadence) that all but one mode honors
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes autonomy is a *user-selectable but bounded* property, not a continuous dial. The framework offers a discrete 4-mode ladder (Manual / Sequential / Parallel / Full Autonomous) at Step 11, recommends a specific rung based on context heuristics ("First-time/critical: Sequential; Trusted/time-critical: Full Autonomous"), and constrains all rungs by an architectural floor: every 5 tasks, a `USER-TEST-N` task is reified into Taskmaster's dependency graph. The floor is structurally enforced because USER-TEST is a *graph node* with `dependencies: [str(end)]` — Taskmaster's dependency engine refuses to start the next task until USER-TEST is marked complete. There is one exception: Full Autonomous mode "auto-completes USER-TEST tasks," which the framework explicitly labels "Skips user validation." The exception is the framework's hedge: it offers maximum autonomy as a *user-acknowledged* choice with a named warning, but otherwise the cadence floor is mandatory. Autonomy and cadence-of-checkpoints are co-designed: the framework picked 5-task cadence as a Miller-chunk-friendly batch size, then made every mode (except Full) honor it. The choice of "graduated ladder + cadence floor" reveals a belief that autonomy is best engineered at *checkpoint cadence*, not at *per-task gating* — the agent has full autonomy *within* a window, and humans inspect outcomes *between* windows.

## Spectrum Positioning

### The Spectrum
- `constant-oversight` ←——————→ `graduated-autonomy`
  - **constant-oversight**: every action requires human approval; checkpoints are dense; no "trust gradient".
  - **graduated-autonomy**: trust expands with context; oversight density is configurable; checkpoint cadence is a calibration parameter.

### This Framework's Position
**Graduated-autonomy with a hardcoded floor** — the framework occupies a clearly-graduated position with a non-negotiable minimum oversight cadence:

1. The 4-mode ladder is monotonic: Manual < Sequential < Parallel < Full Autonomous on the autonomy axis. Each step trades exactly one increment of oversight for one of speed/concurrency.
2. Concurrency is mode-coupled: 1 (Sequential) → 3 (Parallel) → 5 (Full). The numbers are presumably empirically calibrated, not theoretically derived.
3. The mode recommendation (`SKILL.md:243-247`) is *forced* — the agent must surface a specific recommendation, not present neutral choices. This is a soft-coercion toward graduated-autonomy: users who would default to Manual are nudged toward Sequential ("recommended" tag).
4. The cadence floor (every 5 tasks → USER-TEST) is structurally enforced via Taskmaster's dependency engine. Even users who pick the most-autonomous mode honor the floor unless they pick Full Autonomous explicitly.
5. The "All Modes Include" block (`SKILL.md:261-268`) sets the *non-negotiable* floor: datetime tracking, progress logging, branch-per-task git policy, rollback-on-request, state tracking. These are the architectural primitives even Full Autonomous cannot disable.
6. Crash recovery (`has_crash_state` → 4-option resume menu) preserves user-in-the-loop control even after autonomous runs.

The framework's autonomy posture is "user picks the rung; framework enforces the floor; framework can be talked out of the floor only by an explicitly-warned mode."

### What the Opposite Would Look Like
A constant-oversight framework (Superpowers) would:
- Have no autonomy ladder — every task requires explicit user confirmation.
- Have a USER-TEST cadence of 1 (every task), not 5.
- Not present "Full Autonomous" as a sanctioned mode at all.

A purely graduated-autonomy framework with no floor would:
- Allow the user to opt out of USER-TEST entirely from the start.
- Have no fixed cadence — checkpoints would be triggered adaptively (only when the agent flags risk).
- Trust the agent's self-assessment as the primary oversight mechanism.

PRD-Taskmaster's position is in between: it commits to graduated-autonomy as a structure but anchors a cadence floor that survives all but one mode.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--user-interaction--graduated-trust-with-mode-self-selection.md` — User-driven rung selection.
- `assumptions/prd-taskmaster--user-interaction--user-actively-validates-at-checkpoints.md` — The cadence-floor relies on engaged user.
- `assumptions/prd-taskmaster--threat-model--cascade-bounded-by-checkpoint-not-failure-count.md` — Cadence-floor is the cascade circuit-breaker.
- `assumptions/prd-taskmaster--llm-behavior--agents-falsely-mark-complete.md` — Why blind-validator + USER-TEST are needed at every checkpoint.
- `assumptions/prd-taskmaster--llm-behavior--single-retry-then-skip-cascade.md` — Bounded autofix per task within the cadence window.
- `assumptions/prd-taskmaster--threat-model--crashes-are-resumable-environment-failures.md` — Resume options preserve user-in-the-loop after crashes.

### Patterns Explained
- `patterns/prd-taskmaster--economic--four-mode-autonomy-ladder.md` — The ladder structure itself.
- `patterns/prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md` — The cadence floor.
- `patterns/prd-taskmaster--economic--non-skippable-strategic-gates.md` — The "All Modes Include" non-negotiable floor.
- `patterns/prd-taskmaster--organizational--user-test-checkpoint-cadence.md` — How the cadence floor is structurally implemented.
- `patterns/prd-taskmaster--economic--bounded-autofix-retry-once-skip.md` — Per-task budget within the autonomy window.
- `patterns/prd-taskmaster--organizational--fan-out-fan-in-execution-modes.md` — The fan-out at Step 11.

### Interceptions Explained
- `interceptions/prd-taskmaster--attention-director--mode-recommendation-context-mapping.md` — The forced recommendation.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker.md` — The per-task circuit breaker that complements the cadence floor.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--rollback-backup-branch-before-reset.md` — The escape hatch that survives all modes.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection.md` — Recovery preserves user-in-the-loop.
- `interceptions/prd-taskmaster--priority-override--needs-work-soft-gate.md` — Spec-quality threshold honored upstream of mode selection.

## Explanatory Power

### What This Theory Predicts
- The framework should offer multiple modes (graduated). **Confirmed**: 4 modes.
- The most-autonomous mode should have a **named warning**, not be presented as equivalent to others. **Confirmed**: "Skips user validation" warning on Full Autonomous.
- The cadence floor should be **structural** (graph-enforced), not advisory. **Confirmed**: USER-TEST is a Taskmaster task with `dependencies: [str(end)]`.
- The framework should enforce the floor across **all modes except one explicitly opted-out**. **Confirmed**: Full Autonomous is the only mode that auto-completes USER-TEST.
- Per-task autonomy within the window should be **fail-soft and bounded** (retry-once, log-and-skip), so a single task failure cannot eat the whole window. **Confirmed**: `retry once, then log and skip` rule.
- Recovery primitives (rollback, crash-resume) should be **available in all modes**. **Confirmed**: "All Modes Include" block.

### Predictions Confirmed
All six.

### Predictions Not Yet Tested
**Falsifiable prediction**: a future v4 will *not* add a 5th mode "above" Full Autonomous (e.g., "Bypass git checkpoints"). The framework's authors believe the floor of "All Modes Include" rules is the architectural minimum and will not be relaxed even with a more aggressive mode.

**Second prediction**: if the framework adds an *adaptive* USER-TEST cadence (e.g., "every 5 tasks unless the agent flags risk → every 3"), it will be a *tightening* operator only, never a *loosening* one. The cadence-floor is the framework's architectural commitment.

**Third prediction**: the cadence number (5) will *not* change in v4. The Miller-chunk justification is post-hoc but the number is hardcoded throughout the script (`range(5, total + 1, 5)`); changing it would break the validator's task-count clamp [10, 40].

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | graduated-autonomy with hardcoded cadence floor | 4-mode ladder; every-5-tasks USER-TEST as graph-enforced floor; Full Autonomous explicitly opts out |
| Superpowers | strongly constant-oversight | Per-task gates; no autonomy ladder |
| Get-Shit-Done | strongly graduated-autonomy with deviation rules | Auto-mode and yolo-mode toggles |
| BMAD | center, planning oversight + implementation autonomy | Quick Flow / Full Lifecycle ceremony levels |
| Spec Kit | moderate, stage-boundary oversight + intra-stage autonomy | Slash-command boundaries are the gates |
| Claude Code | graduated with multidimensional configuration + hardcoded floor | Multiple independent autonomy variables; safety floor cannot be configured away |
| OpenSpec | graduated, selection-and-warn-not-halt | Warnings rather than halts; humans retain selection authority |

PRD-Taskmaster is structurally most similar to Claude Code (graduated with hardcoded floor), but PRD-Taskmaster's ladder is *uni-dimensional* (speed-vs-oversight only) where Claude Code's is multi-dimensional. PRD-Taskmaster is more constrained than Get-Shit-Done (which doesn't impose a forced cadence floor) and more permissive than Superpowers (which doesn't offer a 4-mode ladder).

## Interactions With Other Theories

- **Error Theory**: Cascade-bounded-by-checkpoint (architectural error) is the *justification* for the cadence floor. If failures were psychological-shaped, the floor would be reasoning-prompted rather than time-shaped.
- **Compliance Theory**: Structural compliance is what makes the cadence floor enforceable — USER-TEST is a Taskmaster graph node, not a prose injunction. The mode recommendation is the one persuasion-shaped element (the agent must surface a specific recommendation).
- **Quality Theory**: Outcome-correct downstream quality (USER-TEST as human verification) is *the same instrument* as the autonomy floor. The cadence floor and the quality floor are the same mechanism viewed from two angles.
- **Specification Theory**: Formal translation upstream is what *enables* graduated autonomy — once the spec is locked, the agent can execute autonomously within the spec's bounds.
- **Novelty Theory**: Uniform process + graduated autonomy = the framework's compromise: novelty is not detected, but the cadence floor catches drift regardless of novelty level.
- **Externalization Theory**: The autonomy ladder relies on prosthetic cognition — the cadence floor only works because USER-TEST tasks are *externalized* into Taskmaster's task graph and persisted in `.taskmaster/state/`. If autonomy state were in-context, mode selection wouldn't survive crashes.
