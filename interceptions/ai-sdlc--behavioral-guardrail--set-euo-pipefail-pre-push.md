# Interception: set -euo pipefail in Pre-Push Chain

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Silent gate-skip cascade — if any gate script (coverage, task-move, attestation-sign) errors due to a typo, missing dependency, or runtime exception, later gates would still run and the push would succeed, silently bypassing the entire safety chain
- **Delivery Mechanism**: shell pragma `set -euo pipefail` at the top of `.husky/pre-push` and each gate script
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .husky/pre-push
- **Line**: 28
- **Quote**:
> set -euo pipefail

- **File**: scripts/check-coverage.sh (line 10), scripts/check-task-moved.sh (line 53), scripts/check-attestation-sign.sh (line 61), scripts/check-skip-ci-marker.sh (line 53), scripts/check-backlog-ascii.sh (line 33), scripts/check-backlog-drift.sh (line 51), scripts/check-orchestrator-state.sh (line 20), scripts/gh-stacked-pr.sh (line 40)
- **Quote**: `set -euo pipefail` (top of each gate / governance script)

## The Interception

### Trigger
Any non-zero exit from a command in the gate chain. Without the pragma, bash continues on error (`set +e` is the default). With `-e`, any non-zero exits the script immediately. With `-u`, any unset variable causes exit. With `-o pipefail`, pipeline failures propagate to the final exit code.

### Redirect
Abort the entire push immediately on the first gate failure. No silent skip, no continuation. Operator must see the failure and address it.

### Mechanism
Shell pragma applied uniformly across the gate-and-governance shell surface (9 files):
1. `.husky/pre-push` orchestrator
2. `scripts/check-coverage.sh`
3. `scripts/check-task-moved.sh`
4. `scripts/check-attestation-sign.sh`
5. `scripts/check-skip-ci-marker.sh`
6. `scripts/check-backlog-ascii.sh`
7. `scripts/check-backlog-drift.sh`
8. `scripts/check-orchestrator-state.sh`
9. `scripts/gh-stacked-pr.sh`

Every gate is hermetic in the sense that a typo or missing tool fails the gate (rather than passing-by-default).

## Failure Mode Analysis

### What Goes Wrong Without This
A typo in `check-coverage.sh` causes the script to exit 0 (default bash behaviour on undefined variable). Husky proceeds to `check-task-moved.sh`. Task-move succeeds. Attestation-sign succeeds. Push succeeds. The actual coverage was never checked. PR opens with under-tested code that passes the local gate vacuously.

### How Common Is This Failure
The framework treats "silent pass on error" as the single most insidious failure mode in shell gates. Provenance: the framework cites "PR #67 hit 79.84% silently" as one motivating incident (coverage was *checked* but the threshold wasn't), and the `set -euo pipefail` defense addresses the broader class.

### Model Specificity
N/A — this is a shell-level concern, not a model-level one. But it protects the model-level gates from silent bypass.

## Layering

### Layer Depth
Meta-interception against the gate chain itself — if any gate fails internally, the chain must fail loudly. This is a defense against the *defense's* failure mode (the gate scripts themselves silently bypassing).

### Related Interceptions
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the chain order
- `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` — the first gate
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — the second gate
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the third gate

### Guards Pattern
Guards the entire pre-push pattern — without `pipefail` the load-bearing order doesn't matter because any gate could silently fail.

### Based On Assumption
Shell defaults (continue on error, unset variables → empty string) are unsafe for governance code. The framework explicitly opts out of the defaults at every gate boundary.

## Effectiveness

### Evidence of Effectiveness
- Applied uniformly across every gate / governance shell script (9 files; verified via `grep -n "set -euo pipefail" .husky/pre-push scripts/*.sh`).
- Hermetic tests at `scripts/check-coverage.test.mjs`, `check-task-moved.test.mjs`, `check-attestation-sign.test.mjs`, etc. test the failure paths.
- The `.husky/pre-push` comment explicitly calls out "use sparingly" for `--no-verify` because these gates exist for documented past silent failures.

### Potential Weaknesses
- The pragma only protects the shell-script gate. A Node.js subprocess error inside the gate (e.g., `node sign-attestation.mjs`) is caught only if the node process exits non-zero.
- Functions invoked under `||` or in conditionals are exempt from `-e` (standard bash semantics) — code in the gate scripts must avoid this idiom.

### Comparable Approaches
Universal shell-scripting best practice. AI-SDLC's distinction is the *uniform* application across every governance script (not just one) and the explicit articulation of the "silent pass" failure mode.

## Theory Linkage

Anchors **error-theory** in the architectural direction at the gate-chain layer. Demonstrates the framework's commitment to "mechanical → hook, never LLM" by hardening every mechanical surface against silent failure.
