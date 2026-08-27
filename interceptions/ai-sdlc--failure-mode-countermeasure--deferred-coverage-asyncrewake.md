# Interception: Deferred Coverage Check via `asyncRewake` Stop Hook

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Premature session termination on under-tested code — the agent finishes implementation, runs tests (which pass), and stops; without a post-stop check, the agent never learns its coverage is insufficient until pre-push or CI
- **Delivery Mechanism**: Stop hook (`deferred-coverage-check.js`) with exit-2 `asyncRewake` semantics that wakes the model when coverage is below threshold
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/deferred-coverage-check.js
- **Lines**: 1-12
- **Quote**:
> /**
>  * AI-SDLC Deferred Coverage Check (asyncRewake Stop Hook)
>  *
>  * Runs the test suite with coverage after the agent stops.
>  * If coverage is below the configured threshold, exits with code 2
>  * which wakes the model via Claude Code's asyncRewake mechanism.
>  *
>  * Exit codes:
>  *   0 = coverage OK, no coverage tool available, or skipped
>  *   2 = coverage below threshold (blocking — wakes the model)
>  */

- **Lines**: 195-220
- **Quote**:
> if (coverage < threshold) {
>   ...
>   process.stderr.write(
>     `AI-SDLC Coverage: ${coverage}% overall (threshold: ${threshold}%).${detail} Please add tests.\n`,
>   );
>   process.exit(2);
> }

## The Interception

### Trigger
Model emits a stop signal (end-of-turn). Stop hooks fire. Hook detects:
- Coverage tool available (`@vitest/coverage-v8` or `-istanbul`).
- At least one source file modified (via `git diff --name-only HEAD~1`).

Runs coverage. If below threshold (default 80%), exits 2.

### Redirect
Exit code 2 triggers Claude Code's `asyncRewake` — the model is re-woken with stderr context like "AI-SDLC Coverage: 79% overall (threshold: 80%). Low coverage in: orchestrator (78.3%), reference (75%). Please add tests." The model continues the session and addresses the coverage gap.

### Mechanism
Stop hook architecture: Claude Code invokes the script when the model stops. Exit code 0 = let the stop proceed. Exit code 2 = wake the model with the stderr content. The script also handles:
- Missing coverage provider → exit 0 (graceful)
- Timeout (default 120s, configurable via coverage-config.yaml) → exit 0 (don't punish slow coverage)
- Test failures (not just coverage) → exit 2 with actionable summary

## Failure Mode Analysis

### What Goes Wrong Without This
Agent finishes coding, runs `pnpm test` (passes), stops. Coverage was actually 75%. Pre-push hook fails later (the harder-to-debug failure point). Operator must look at the coverage report after the push aborts. Net: the failure is detected hours later than it could have been.

The asyncRewake puts the coverage check at the *earliest* possible point — immediately after the agent thinks it's done.

### How Common Is This Failure
Common when agents complete implementation believing the tests they wrote are sufficient.

### Model Specificity
Depends on Claude Code's `asyncRewake` semantics — not all platforms support this.

## Layering

### Layer Depth
First-order architectural countermeasure operating at the earliest detection point. Layered with:
- Pre-push hook coverage check (later, but enforces structurally)
- CI codecov gate (latest, but authoritative)
- The `test:coverage` script being explicit (vs `--coverage` passthrough)

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` — the pre-push sibling
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — the pre-commit checklist mentions `pnpm test:coverage`

### Guards Pattern
Guards the test-first behavioral pattern at the *earliest* possible enforcement point. Reinforces the cost-of-failure-shift-left economic principle.

### Based On Assumption
The earlier a failure is detected, the cheaper it is to fix. AsyncRewake gives the agent a chance to fix while still in context, before push.

## Effectiveness

### Evidence of Effectiveness
- Three coverage surfaces (Stop hook, pre-push, CI) — same check, escalating cost.
- Graceful handling of missing tooling, timeouts, no-source-files cases.
- Specific failure messages identifying which packages are low.

### Potential Weaknesses
- Coverage parsing regex (`/All files\s*\|\s*([\d.]+)/`) is brittle to vitest format changes.
- Timeout default 120s — long test suites may run twice (here + pre-push).
- AsyncRewake is a Claude Code platform feature; cross-harness support varies.
- The hook runs `git diff HEAD~1` to skip non-source changes; first-commit branches with single commit fall through differently.

### Comparable Approaches
Unique. Other frameworks have coverage gates but not at the Stop-hook boundary with model-rewake semantics.

## Theory Linkage

Anchors **error-theory** in the architectural direction with explicit cost-of-failure economics: detect at the earliest layer, escalate to structural enforcement later. Supports **economic-theory** at the failure-cost shift-left level.
