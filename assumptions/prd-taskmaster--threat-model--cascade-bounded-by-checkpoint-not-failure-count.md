# Assumption: Failure Cascades Are Bounded by 5-Task Checkpoints, Not by Failure Count

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md.pre-codify
- **Lines**: 1228-1233
- **Quote**:
> AUTONOMOUS EXECUTION RULES:
> - Do NOT ask user for input unless critical error
> - If task fails tests: retry once, then log and skip
> - If dependency missing: log and skip
> - Continue until USER-TEST-{N} reached

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 269-292 — codified mode descriptions retain forward-only progression. None of them include a circuit breaker on failure count.
- **File**: prd-taskmaster/script.py, Lines 514-563 — USER-TEST tasks are inserted unconditionally every 5 tasks regardless of execution success.
- **File**: prd-taskmaster/script.py, Lines 540-554 — USER-TEST template includes "If Tests Fail: Document issue in .taskmaster/docs/progress.md / Create fix tasks before proceeding / Do NOT continue to next tasks until fixed" — but this triggers ONLY when the human chooses not to type "passed".
- **File**: prd-taskmaster/SKILL.md, Lines 285-288 — "Full Autonomous: Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks. Only stop when ALL tasks complete." — explicit removal of the 5-task ceiling.

## The Assumption

PRD-Taskmaster's cascade model is time-shaped, not severity-shaped. The framework permits up to 5 tasks of failures, skips, and silent-defer-to-later before requiring human intervention (the next USER-TEST). There is no "after 3 failed tasks, halt" circuit breaker, no "if dependency-skip rate > 50%, escalate", no "if tests-fail-twice-in-a-row, stop". The blast radius of any one failure is structurally bounded by reaching the next 5-task gate, AND the framework relies on the human to detect accumulated damage at that gate.

## Why This Is an Assumption

This is a deliberate design choice. BMAD has a "three-failure-halt" pattern. spec-kit has artifact-cascade gates. Claude Code has hard floors on certain operations. PRD-Taskmaster picks a different cascade model: forward progress until the next periodic checkpoint, with skip-and-log as the universal fallback. A framework with a different threat model might treat repeated failures as a signal of systemic problems (PRD ambiguity, tooling failure, model degradation) and halt for diagnosis.

## Implications

- A run with 4 failed tasks (all skipped) reaches USER-TEST-1 with the user expected to discover the failures from `progress.md`. The framework does not surface "by the way, I skipped 4 tasks" prominently — the user must read.
- "Full Autonomous" mode explicitly REMOVES the 5-task cascade ceiling — auto-completing USER-TESTs means the cascade window is the entire run. The framework warns about this but ships it.
- The skip-and-log policy means downstream tasks of a skipped dependency will themselves fail and skip — a cascade of cascades, ALL bounded only by the USER-TEST.
- Combined with the parallel-mode 3-5 concurrency, the 5-task window with parallelism could see ~15 in-flight tasks contributing to silent failure — far more than 5 actual sequential cancellations.
- The progress.md log is append-only and ordered chronologically, so the cascade evidence is reconstructable post-hoc — the framework prioritizes forensics over prevention.

## Dependencies and Conflicts

### Depends On
- 5-task windows are short enough that cascades are recoverable.
- Skipped tasks rarely cause downstream catastrophes (dependencies are loose).
- The user reads progress.md at every USER-TEST and notices the skip notes.
- "Critical errors" (which DO halt — per SKILL.md.pre-codify:1229) are correctly recognized by the agent.

### Conflicts With
- BMAD-style failure-count circuit breakers.
- Frameworks where one failure triggers full halt-for-diagnosis.
- Strict-dependency workflows where any skip is catastrophic.

### Related Patterns
- Forward-only progression with periodic recovery as `organizational/pipeline` + periodic `review-gate`.
- Append-only progress.md as forensic-trail pattern.
- 4-mode autonomy ladder where Full Autonomous explicitly waives this defense.

### Related Interceptions
- The retry-once-then-skip rule as a `failure-mode-countermeasure` against runaway retry loops.
- USER-TEST as `attention-director` for the human to inspect the cascade window.
- "If Tests Fail: Do NOT continue" — a human-side cascade-stopper.

### Theory Linkage
- **threat-model / cascade-model**: explicitly time-shaped (5-task window) rather than count-shaped (N failures).
- **error-theory** (architectural with periodic recovery): cascades are bounded structurally, not by recognition of severity.
- **autonomy-theory** (graduated-autonomy): the cadence of recovery IS the autonomy boundary; the agent gets autonomy until the next gate.
