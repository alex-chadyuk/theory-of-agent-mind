# Pattern: Deferred Coverage Check — Stop-Hook AsyncRewake to Avoid Blocking Main Flow

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/hooks/deferred-coverage-check.js`
- **Lines**: 1-11, 195-218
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
>
> ...
>
>   const coverageMatch = stdout.match(/All files\s*\|\s*([\d.]+)/);
>   const threshold = 80;
>
>   if (coverageMatch) {
>     const coverage = parseFloat(coverageMatch[1]);
>     if (coverage < threshold) {
>       ...
>       process.stderr.write(
>         `AI-SDLC Coverage: ${coverage}% overall (threshold: ${threshold}%).${detail} Please add tests.\n`,
>       );
>       process.exit(2);
>     }
>     process.exit(0);
>   }

### Additional Occurrences

**`ai-sdlc-plugin/plugin.json`** — the hook is wired as a `Stop` event handler with `asyncRewake: true` (per the framework report `hooks/deferred-coverage-check.js` row).

**`.ai-sdlc/coverage-config.yaml` references** — hook lines 63-86 read the config for `excludeWorkspaces` + `maxDurationMs` (default 120000ms / 2min).

**Lines 132-156 — early-return optimizations:**
- If no source files changed in the last commit, exit 0 immediately
- If turbo/nx detected without a `test:coverage` script, skip rather than fail
- If coverage provider not installed, skip gracefully

## Pattern Description

AI-SDLC runs its coverage check as a **`Stop`-event hook** with `asyncRewake` rather than as a per-tool-call PreToolUse / PostToolUse hook. The hook fires after the agent has finished its turn — not before each tool call, not after each tool call — and runs the full test suite with coverage in the background. If coverage falls below 80%, the hook exits with code 2, which Claude Code's asyncRewake mechanism interprets as "wake the model and tell it the coverage failed" — the agent gets a stderr message asking it to add tests, but only *after* it has completed its main work.

This is a deliberate cost-allocation choice. Coverage is expensive to compute (full test suite, up to 120s by default), it requires source files to actually exist (so it can't run before the agent writes code), and re-running it on every tool call would be wasteful (the agent's per-tool work doesn't usually change coverage). By deferring it to the Stop event, the framework ensures coverage is computed *exactly once* per agent turn, *only after* the agent has produced code, and *only when* there are actually source files to check (the hook's early-return path skips when no source files changed in HEAD~1).

The hook is also notable for what it *doesn't* do at the pre-push layer: `.husky/pre-push` runs `scripts/check-coverage.sh` as the first gate in the load-bearing chain (coverage → task-move → attestation-sign). So coverage is checked twice — once at agent-stop (asyncRewake to fix in-session), once at pre-push (hard gate that blocks the push). The agent-stop check is the cheap-feedback layer (catch it before the human types `git push`); the pre-push check is the authoritative gate.

## Underlying Theory

The framework treats coverage as a *batch-friendly* signal: its value comes from running once on the complete diff, not from running on every intermediate state. Running coverage per-tool-call would be a category error — the agent's intermediate states are not the artifact being measured.

The cost being spent: the deferred coverage run itself (~120s maximum, gracefully timing out if exceeded), the Stop-hook scaffolding, the asyncRewake mechanism that lets the hook re-wake the model after exiting.

The cost being saved: not running the test suite on every tool call (which would be wasted compute for changes that don't affect coverage), not blocking the agent's main flow on coverage (the agent finishes its primary work first, then deals with coverage as a re-wake task), not failing the push at the husky layer for in-session-fixable coverage issues.

The risk being taken: an agent might "complete" its turn with low coverage, get re-woken to add tests, and then have to redo work it thought was done. The framework accepts this because the re-wake is *much* cheaper than the pre-push failure (which forces the operator to re-launch the agent or fix manually).

## Mechanism

### Structure
1. Agent finishes its turn (no more tool calls scheduled)
2. Claude Code fires the `Stop` event
3. `deferred-coverage-check.js` reads stdin (the Stop event payload)
4. Early returns: no source files changed → exit 0; turbo/nx without test:coverage → exit 0; no coverage provider installed → exit 0
5. Runs `pnpm test:coverage` (or equivalent) with bounded timeout (default 120s)
6. Parses `All files | <pct>` from stdout
7. If coverage < 80% → exit 2 with stderr message → asyncRewake wakes the model with the message
8. Otherwise → exit 0 (no rewake)

### Enforcement
- Stop-hook + asyncRewake — the model is woken with the stderr message, not blocked from completing
- Threshold is fixed at 80% (configurable via `.ai-sdlc/coverage-config.yaml` for excludeWorkspaces but not for the threshold itself in this hook)
- Bounded timeout — 120000ms default; the hook exits 0 (no block) if the timeout fires (treats timeout as "couldn't measure" rather than "failed")
- Defense-in-depth — the pre-push gate (`.husky/pre-push` → `check-coverage.sh`) is the authoritative layer; the Stop hook is the feedback layer

### Variations
- **Per-workspace exclusion** — `excludeWorkspaces` list in coverage config supports multi-package monorepos where some packages are intentionally low-coverage (e.g., type-only packages)
- **Graceful skip** — missing coverage provider, turbo without test:coverage script, no source-file changes → all exit 0
- **Test-failure detection** — if tests fail (not coverage), the hook reports which package/suite failed (parsing FAIL / failed-count patterns) and exits 2 with a one-line actionable message

## Cross-References

### Relies On Assumptions
- The agent's stop event reliably fires at end-of-turn
- Coverage on the complete diff is a more meaningful signal than coverage on intermediate states
- AsyncRewake is a reliable mechanism for re-engaging the model
- 80% lines coverage is the right threshold (the pre-push gate uses the same)

### Protected By Interceptions
- Bounded timeout prevents the hook from hanging the Stop event indefinitely
- The pre-push gate is the authoritative second layer
- Graceful skip paths prevent the hook from blocking on environment-specific issues (no coverage provider, etc.)
- Source-file-changed early return prevents wasted runs when only docs changed

### Composes With Patterns
- `ai-sdlc--economic--docs-only-pipeline-short-circuit` (same instinct: don't pay coverage cost when there are no source-file changes)
- The pre-push husky chain ordering (coverage → task-move → attestation-sign) is the authoritative-gate layer

### Instances Across Frameworks
- **Most frameworks** treat coverage as a CI-only concern (deferred to GitHub Actions). AI-SDLC is distinctive in running coverage *in-session* via Stop hook so the agent can fix it before the operator pushes.
- **Claude Code (Anthropic's)**: the asyncRewake mechanism is the platform feature this pattern relies on; AI-SDLC is one of the more explicit consumers of it.
- **PRD-Taskmaster**: deferred-script-checks at fixed cadence — different cadence (every 5 tasks) but same instinct.

### Theory Linkage
This pattern serves the framework's **quality-theory** (process-correct via verifiable artifacts) by making coverage an in-session concern rather than a pre-push concern. It also engages **autonomy-theory** — the asyncRewake mechanism is the framework's way of giving the agent a second chance to fix the artifact before escalating to the operator.

## Economic Attributes
- **Cost Tier**: medium (one full test-suite run per agent turn, capped at 120s, with multiple early-return paths to reduce frequency)
- **When to Skip**: Cannot skip the Stop hook (it's wired in plugin.json). The hook itself early-returns gracefully when there's nothing to measure. Operator override: set `AI_SDLC_SKIP_COVERAGE_GATE=1` skips the pre-push gate, not the Stop hook.
- **Tradeoff**: Gained — in-session feedback on coverage (cheaper to fix than re-launching after pre-push failure); coverage measured exactly once per turn (not per tool call); the agent gets a re-wake opportunity to add tests. Sacrificed — up to 120s per Stop event when coverage actually runs; the asyncRewake re-engages the model which adds another turn; potential for the re-wake to introduce new coverage issues recursively. Risked — the hook may early-return when it shouldn't (e.g., if the diff detection logic misses changed files), letting low-coverage code reach the pre-push gate; the framework hedges by treating the pre-push gate as authoritative.
