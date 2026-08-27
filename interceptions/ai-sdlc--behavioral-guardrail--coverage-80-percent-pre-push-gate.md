# Interception: 80% Coverage Pre-Push Gate

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Under-tested code reaching the PR — agent ships changes that pass build/lint but lack test coverage, allowing the work to enter review without verifying behaviour at the unit level
- **Delivery Mechanism**: `.husky/pre-push` script `scripts/check-coverage.sh` — hard-blocks push if any workspace package falls below 80% lines coverage
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/check-coverage.sh
- **Lines**: 8, 17, 44-67
- **Quote**:
> # Pre-push coverage gate: runs `pnpm test:coverage` across the workspace and
> # fails if any package's `coverage/coverage-summary.json` reports `lines.pct`
> # below the 80% codecov patch target. Mirrors the codecov gate so we catch
> # regressions locally instead of after the PR is opened.
> THRESHOLD="${AI_SDLC_COVERAGE_THRESHOLD:-80}"
> ...
> while IFS= read -r summary; do
>   ...
>   BELOW="$(awk -v p="$PCT" -v t="$THRESHOLD" 'BEGIN{print (p<t)?1:0}')"
>   if [ "$BELOW" = "1" ]; then
>     echo "[coverage-gate] FAIL: ${PKG} lines coverage ${PCT}% < ${THRESHOLD}%"
>     FAILED=1
>   fi

- **File**: .husky/pre-push (lines 30, 28)
- **Quote**:
> set -euo pipefail
> ./scripts/check-coverage.sh

## The Interception

### Trigger
Every `git push` from a project worktree. The husky pre-push hook fires, runs the coverage gate as Step 1 (load-bearing order: coverage → task-move → attestation-sign).

### Redirect
Hard block — exit 1, push is aborted. Operator must add tests, then re-push. Skip via `AI_SDLC_SKIP_COVERAGE_GATE=1` (documented but discouraged — the comment says "Use sparingly — the gate exists because PR #67 hit 79.84% silently").

### Mechanism
Shell script runs `pnpm -r test:coverage`, parses each workspace package's `coverage/coverage-summary.json`, compares `lines.pct` against the threshold (default 80, env-tunable). Any package below → fail. The build is run first because some packages import from compiled `dist/` exports (AISDLC-212 root cause).

## Failure Mode Analysis

### What Goes Wrong Without This
Agent ships code without tests. Build/lint pass (no compile errors, no style errors). Push succeeds. PR opens. Codecov's CI-side patch gate eventually catches it — but only after CI has run, attestation has been signed, and reviewers have spent context. Operator must do a rework cycle. The local gate moves the failure earlier (= cheaper).

### How Common Is This Failure
Provenance: PR #67 hit 79.84% silently — the gate was added in response. The 79.84% figure suggests the failure mode is "just-below-threshold" rather than "wholly-untested," which is the most insidious version (agent added some tests but not enough).

### Model Specificity
General. Any agent following the implement-then-test workflow can produce under-tested commits.

## Layering

### Layer Depth
First-order interception. Meta-layered with:
- **`deferred-coverage-check.js`** — the Stop hook that runs coverage when the model stops, exits 2 to wake the model via `asyncRewake` if below threshold. This is the EARLIER signal.
- **Codecov CI gate** — the LATER signal (CI-side).

The local pre-push gate is the middle layer between these two.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--deferred-coverage-asyncrewake` — the Stop-hook variant
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the husky chain order
- `ai-sdlc--attention-director--pre-commit-checklist-injection` — the operator-facing reminder

### Guards Pattern
Guards the test-first behavioral pattern. Enforces the framework's quality-theory in the process-correct direction: a PR cannot push without coverage, regardless of how good the code looks.

### Based On Assumption
Agents under-test by default unless coverage is structurally required. The gate makes the requirement mechanical rather than persuasive.

## Effectiveness

### Evidence of Effectiveness
- Provenance: PR #67 incident.
- Hermetic test at `scripts/check-coverage.sh` (wired via `pnpm test:drift-gate`).
- Run as the FIRST gate in the husky chain — fails fast.
- Combined with the asyncRewake Stop-hook variant for earlier surfacing.

### Potential Weaknesses
- 80% is package-aggregate; an individual high-impact file could be 0% if the package contains other well-tested files.
- The skip-env-var (`AI_SDLC_SKIP_COVERAGE_GATE=1`) is honored — an operator under deadline pressure could disable.
- `git push --no-verify` bypasses everything (documented in the husky comment).

### Comparable Approaches
BMAD requires test coverage but at a different gate point. AI-SDLC's distinction is the *three* coverage surfaces (Stop hook, pre-push gate, CI codecov) — the same check at three different stages of cost.

## Theory Linkage

Anchors **quality-theory** in the process-correct direction: tests are a precondition of push, not an optional addition. Supports **error-theory** at the architectural level: missing tests are a structural failure caught by structural enforcement.
