# Assumption: A Single Retry Is Sufficient — Then Skip and Continue

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md.pre-codify
- **Lines**: 1228-1234
- **Quote**:
> AUTONOMOUS EXECUTION RULES:
> - Do NOT ask user for input unless critical error
> - If task fails tests: retry once, then log and skip
> - If dependency missing: log and skip
> - Continue until USER-TEST-{N} reached
> - Update execution state after each task

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 269-292 — codified execution mode descriptions retain the same forward-only, no-deep-retry posture.
- **File**: prd-taskmaster/script.py, Lines 174-180 — `subprocess.run(["taskmaster", "--version"], …, timeout=10)` — single attempt; on `subprocess.TimeoutExpired` or `FileNotFoundError`, returns `None` (no retry).
- **File**: prd-taskmaster/script.py, Lines 686-689 — `taskmaster init` has a single 60s timeout and no retry; on failure, just emits the error JSON.
- **File**: prd-taskmaster/script.py, Lines 198, 225 — `try/except (json.JSONDecodeError, KeyError): pass` swallows config / state corruption silently.

## The Assumption

PRD-Taskmaster assumes that when an autonomous task fails, ONE retry is the right amount of recovery effort, and that further failure should result in skip-and-log rather than escalation, deeper retries, or task replanning. The framework treats failures as isolated and recoverable-by-skipping — there is no exponential-backoff retry policy, no "retry with different parameters" branch, and no escalation path other than reaching the next USER-TEST checkpoint. Errors do not cascade; they get walked around.

## Why This Is an Assumption

This is a claim about both error rates and error nature: that LLM-driven task failures are usually transient (one retry catches them), that residual failures are usually safe to skip (the dependency graph is loose enough), and that the user will not notice or care about skipped tasks until USER-TEST. A framework with a different cascade model might use circuit breakers (halt the whole run after N failures), or aggressive replanning (spawn a fix-task for every failure), or strict-stop (one failure = halt). PRD-Taskmaster picks the least-interruptive option.

## Implications

- A run with 5 failed tasks could reach USER-TEST with 5 silent skips logged in `progress.md` and the user unaware until they look.
- "Dependency missing" handling (skip-and-log) means downstream tasks of the missing dependency will also fail — no fan-out cancellation.
- The "retry once" budget is hardcoded; there is no policy for "retry with research:true on a different model" or "retry with smaller scope".
- Combined with the every-5-tasks USER-TEST cadence, the worst-case undiscovered-failure window is 5 tasks.
- Full Autonomous mode auto-completes USER-TESTs (SKILL.md:287), so the framework can in principle reach end-of-run with substantial silent skips. This is the riskiest combination but the framework still ships it.

## Dependencies and Conflicts

### Depends On
- Failures are usually transient, not deterministic.
- Skipped tasks don't catastrophically break the run (loose dependencies).
- The user reviews `progress.md` after USER-TEST and notices skip notes.
- The framework's USER-TEST template ("If Tests Fail: ... Do NOT continue", script.py:548-551) handles human-recovery from accumulated skips.

### Conflicts With
- Frameworks with circuit breakers (BMAD's three-failure-halt).
- Frameworks that escalate to human on first failure.
- Strict-dependency workflows where skipping a single task breaks all subsequent ones.

### Related Patterns
- Forward-only progress with periodic checkpoints.
- Append-only progress.md as durable failure log.
- "Continue until USER-TEST-{N} reached" as soft-bounded blast radius.

### Related Interceptions
- The retry-once rule itself is a `failure-mode-countermeasure` — caps wasted compute on stuck tasks.
- "If Tests Fail: Document issue in .taskmaster/docs/progress.md / Create fix tasks before proceeding / Do NOT continue to next tasks until fixed" (USER-TEST template) is a HUMAN-side cascade-stopper.

### Theory Linkage
- **error-theory** (architectural with soft cascade containment): failures are bounded by the next USER-TEST, not by failure-count circuit breakers. The cascade window is time-shaped (5 tasks), not severity-shaped.
- **autonomy-theory** (graduated-autonomy): the framework chooses to lean toward autonomy at the failure boundary — skip rather than escalate.
