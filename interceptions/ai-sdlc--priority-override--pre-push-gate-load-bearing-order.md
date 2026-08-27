# Interception: Pre-Push Gate Load-Bearing Order (Coverage → Task-Move → Attestation-Sign)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: priority-override
- **Target Failure Mode**: Cryptographic invariant violation via ordering inversion — if attestation-sign runs before task-move, the envelope's `contentHashV4` field hashes the OLD path (`backlog/tasks/...`) while the PR diff carries the NEW path (`backlog/completed/...`), and the CI verifier rejects
- **Delivery Mechanism**: `.husky/pre-push` script order with explicit "ORDER IS LOAD-BEARING" comment
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .husky/pre-push
- **Lines**: 1-32
- **Quote**:
> # Husky pre-push hook. Order matters:
> #
> #   1. Coverage gate (existing) — fails fast on under-tested code so we don't
> #      sign an attestation for a build we'd reject anyway.
> #   2. Auto-close backlog task (AISDLC-220) — when any commit in the push range
> #      has `(AISDLC-N)` in its subject and the task file is still in
> #      `backlog/tasks/`, moves the file ... ORDER IS LOAD-BEARING — MUST run
> #      BEFORE attestation-sign (item 3 below). The attestation envelope's
> #      `contentHashV4` field binds `{path, headBlobSha}` per changed file;
> #      if the task move happens AFTER attestation sign, the envelope hashes the
> #      OLD path (`backlog/tasks/…`) while the PR diff contains the NEW path
> #      (`backlog/completed/…`) — verify-attestation would reject the envelope.
> #   3. Auto-sign attestation (AISDLC-133) ...

- **File**: scripts/check-task-moved.sh (lines 31-39)
- **Quote**: "ORDER IS LOAD-BEARING (see AISDLC-220 AC #2): attestation's contentHashV4 binds {path, headBlobSha} per file. If the task move happens AFTER attestation sign, the envelope hashes the OLD path..."

## The Interception

### Trigger
Every `git push` from a project worktree. The three gates fire in fixed order: coverage (1), task-move (2), attestation-sign (3). The order is documented as load-bearing.

### Redirect
The order is enforced by:
- Sequential script invocation in `.husky/pre-push`.
- `set -euo pipefail` aborts on first failure (coverage fails → task-move never runs → attestation-sign never runs).
- Each script is idempotent on re-push (so if gate 2 commits a chore and exits 1 to force re-push, gate 3 runs cleanly on the second push).

### Mechanism
Husky pre-push hook calls the three scripts in order. The chain is enforced by file content + `set -euo pipefail` + documented rationale. Each script has its own idempotency mechanism (HEAD subject pattern detection) to handle the re-push case correctly.

## Failure Mode Analysis

### What Goes Wrong Without This
Suppose task-move runs AFTER attestation-sign:
1. `check-attestation-sign.sh` signs the envelope hashing `backlog/tasks/<id>.md` and `backlog/tasks/<id>.md.headBlobSha`.
2. `check-task-moved.sh` moves the file to `backlog/completed/<id>.md`.
3. Push proceeds. PR opens.
4. CI `verify-attestation.yml` runs. The verifier computes `contentHashV4` from the PR head's file set, which contains `backlog/completed/<id>.md`. The envelope's hash contains `backlog/tasks/<id>.md`. **Mismatch.** Verifier rejects.
5. Operator must triage why a valid-looking attestation rejects.

### How Common Is This Failure
The framework treats this as the canonical example of why pre-push order is load-bearing. Documented in three places (the husky comment, the task-move script comment, and the framework report) with the same wording.

### Model Specificity
N/A — this is a shell-script order, not a model-side concern.

## Layering

### Layer Depth
Meta-priority-override against ordering attacks. The interception prevents the cryptographic invariant of `contentHashV4` from being violated by an ordering inversion. Layered with:
- The verifier's own `contentHashV4` check (CI-side backstop)
- The signer's `--review-verdicts` requirement (must point at the verdict file before signing)
- The chore-commit allowlist in the verifier (catches non-allowlisted paths in chore commits)

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` — gate 1
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — gate 2
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — gate 3
- `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push` — the abort-on-first-failure pragma

### Guards Pattern
Guards the DSSE attestation pattern's content-hash invariant. The order is the *constructive* defense; the verifier's check is the *detective* defense.

### Based On Assumption
Cryptographic invariants encoded in shell-script gates can be silently violated by reordering. The framework treats ordering as a first-class API of the chain and documents it with the same care as a function signature.

## Effectiveness

### Evidence of Effectiveness
- Documented in three places with the same explanatory text.
- Hermetic tests for each gate verify behaviour at the gate level.
- The verifier's content-hash check is the downstream backstop.

### Potential Weaknesses
- Order enforcement relies on the husky script being correct. A contributor adding a new gate could insert it in the wrong place.
- The comment block is the only formal declaration; if the wiring is moved, the comment may not.
- The skip env vars per gate (`AI_SDLC_SKIP_*`) allow gate-by-gate disable; an operator disabling gate 2 only would silently bypass the order.

### Comparable Approaches
Most frameworks have pre-commit/pre-push hooks but don't document the *order* as load-bearing. AI-SDLC's contribution is treating order as a first-class API surface.

## Theory Linkage

Demonstrates **compliance-theory** structure-based commitment at the cryptographic-invariant level. The framework chose to encode the ordering in shell code (mechanical) rather than instructing the agent to call them in order (verbal). Supports **error-theory** at the architectural level: invariant violations are caught by structural ordering, not by post-hoc verification alone.
