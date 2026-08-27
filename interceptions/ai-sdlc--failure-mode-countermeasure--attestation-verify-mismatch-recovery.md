# Interception: AttestationVerifyMismatch Handler (Budget 1 + Atomic Rebase + Re-Sign)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: After a sibling PR merges into `main`, the worker's DSSE envelope's `contentHashV4` (per-file `{path, headBlobSha}` map) no longer matches the post-rebase head — `verify-attestation.yml` rejects the envelope as stale. The reviewed content is genuinely different (or the per-file blob SHA changed), so the verifier is *correct* to reject. The worker must rebase and re-sign atomically — but cannot do so by judgment alone because attestation is a load-bearing required check on `main`.
- **Delivery Mechanism**: declarative handler in `orchestrator-failure-patterns.yaml` + `attestation-verify-mismatch.ts` handler that invokes the existing `scripts/check-attestation-sign.sh` (AISDLC-102) to re-sign atomically and force-push with lease
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 46-49
- **Quote**:
> - mode: AttestationVerifyMismatch
>   budget: 1
>   escalateImmediately: false
>   description: 'CI reports contentHashV3 mismatch after a sibling PR merged. Re-sign attestation per AISDLC-102; re-spawn 3 reviewers if contentHashV3 changed.'

Supporting (handler implementation):
- **File**: pipeline-cli/src/orchestrator/playbook/handlers/attestation-verify-mismatch.ts
- **Lines**: 1-67
- **Quote**:
> Detection: CI's `ai-sdlc/attestation` reports a `contentHashV3 mismatch` after a sibling PR merged into main. The attestation envelope was signed against the pre-rebase head; the merge changed the per-file content binding.
>
> Remediation: pre-sign rebase per AISDLC-102 — re-sign the attestation with the new `contentHashV3`. If the content actually changed (not just the SHA-1) we additionally re-spawn the 3 reviewers because the diff they reviewed is no longer the diff merging.

Detection regex (same file, lines 19-21):
> const ATTESTATION_MISMATCH_PHRASES = /contentHashV3\s+mismatch|attestation.*mismatch|attestation.*verify.*failed/i;

Operator-side counterpart (cross-reference):
- **File**: docs/operations/merge-queue-rebase-recovery.md — the human-side runbook for the same condition when the orchestrator is not driving (e.g., operator-initiated rebase). CLAUDE.md "Review attestations" section names this runbook as the canonical recovery path: "*correctly rejects when a sibling PR modified the same files, because the reviewed content genuinely changed — operator must rebase + re-sign in that case, see `docs/operations/merge-queue-rebase-recovery.md`*."

## The Interception

### Trigger
A push or CI failure whose stderr matches the attestation-mismatch regex (`contentHashV3 mismatch | attestation.*mismatch | attestation.*verify.*failed`). The handler's `detect()` predicate fires.

### Redirect
1. Invoke `scripts/check-attestation-sign.sh` in the worktree with `AI_SDLC_SKIP_ATTESTATION_SIGN=''` (force-enabled). The script computes fresh `contentHashV3` + `contentHashV4` against the new HEAD and writes a new DSSE envelope as a chore commit.
2. Re-push the branch with `--force-with-lease` (rebase moved the SHA; lease-protection preserves any co-pusher's work).
3. On success: state `FINALIZING`, audit-emit `AttestationStaleAfterRebase`.
4. On either step's failure: `budget-exhausted` with stderr-truncated note.

The handler relies on the existing `check-attestation-sign.sh` rather than reimplementing signing — the pre-push hook AND the recovery handler share the same signer (AISDLC-102 / AISDLC-133), so attestations signed by either path are bit-identical.

### Mechanism
Per-mode handler with **budget: 1**. The re-sign is intentionally atomic: a single chore commit that re-binds the envelope to the post-rebase content; the next push carries both the rebased work and the fresh envelope. No "rebase then push then re-sign then push again" sequence — that would create a window where verify-attestation re-fires on the old envelope.

The handler delegates the actual signing to the shell script (`scripts/check-attestation-sign.sh`) rather than re-implementing it inline — same signer used in the pre-push hook auto-sign path, so the recovery converges to the same envelope a clean run would produce.

## Failure Mode Analysis

### What Goes Wrong Without This
After a sibling PR merge:
- The worker's envelope is stale relative to the new HEAD (contentHashV4 binds per-file `headBlobSha`).
- `verify-attestation.yml` (a required status on `main`) fails the envelope check.
- Without a recovery path, the worker either escalates (operator does the manual rebase + re-sign described in `merge-queue-rebase-recovery.md`) or pushes the same stale envelope again and loops.
- Multiplied across parallel workers in `/loop /ai-sdlc execute`, the operator becomes a bottleneck.

The handler closes this by automating the same steps the operator runbook describes — atomic rebase + re-sign + force-push-with-lease.

### How Common Is This Failure
Common in merge-queue-active periods. The framework's defense-in-depth shows the priority:
- `contentHashV4` is designed to *minimize* this trigger (per-file binding survives sibling PRs that didn't touch the same files; see `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4`).
- `CONTENTHASHV4_IGNORE_FILES` excludes shared-churn files (`pnpm-lock.yaml`, `CHANGELOG.md`, package CHANGELOGs) from the binding to prevent the re-sign loop on tooling automation (see `ai-sdlc--economic--contenthashv4-ignore-files-defending-re-sign-loops`).
- This handler is the *last-resort* recovery when the binding genuinely invalidates (a sibling PR really did touch the worker's files).

### Model Specificity
N/A — detection is pure stderr regex; remediation is shell-driven re-sign. The "re-spawn 3 reviewers if contentHashV3 changed" clause in the YAML description is honored at the dispatch level (the handler's `recovered` → `FINALIZING` state lets the orchestrator decide whether content changed enough to re-review).

## Layering

### Layer Depth
First-order with budget. **Operator-side equivalent exists** as the `docs/operations/merge-queue-rebase-recovery.md` runbook — same recovery, different driver (operator vs orchestrator). The handler is the orchestrator-driven automation of the operator runbook; both converge to the same signer (`scripts/check-attestation-sign.sh`).

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent budget catalogue
- `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` — the per-file binding scheme this handler defends
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the same shell script (pre-push auto-sign) the handler invokes here
- `ai-sdlc--economic--contenthashv4-ignore-files-defending-re-sign-loops` — the upstream defense that minimizes triggers of this handler
- `ai-sdlc--failure-mode-countermeasure--rebase-conflict-recovery` — the adjacent recovery for the conflict-during-rebase case (this handler assumes a clean rebase already happened or will happen as part of the re-sign flow)

### Guards Pattern
Guards `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` — the attestation gate is the framework's load-bearing review-binding mechanism; without a recoverable path for sibling-PR invalidation, the gate would become a frequent escalation point. Also guards `ai-sdlc--organizational--merge-queue-rollup-single-required-check` — the single rollup check expects all sub-gates (including attestation) to recover gracefully.

### Based On Assumption
- Sibling-PR rebase is **normal**, not exceptional, in an autonomous-loop environment (parallel workers + active merge queue).
- The re-sign is **deterministic** — given the same post-rebase tree + verdict file, the signer produces a bit-identical envelope. Codified in `ai-sdlc--agent-capability--deterministic-pipeline-is-cheaper-than-llm-judgment`.
- Atomic recovery (single chore commit) is structurally safer than multi-step (which would create an inconsistent intermediate state).

## Effectiveness

### Evidence of Effectiveness
- The handler reuses the proven `scripts/check-attestation-sign.sh` signer (covered by `scripts/check-attestation-sign.test.mjs`), so the recovery path produces envelopes identical to the clean-run path.
- Budget of 1 + atomic re-sign + lease-protected force-push: bounded work, bounded failure window.
- Audit event `AttestationStaleAfterRebase` makes the recovery visible (consistent with Vision §4 "Honest failure modes").
- The `merge-queue-rebase-recovery.md` runbook is the human-readable form of the same recovery — two surfaces, one mechanism, increasing confidence the recovery is correct.

### Potential Weaknesses
- Detection regex matches `contentHashV3` — the v4 successor introduced in AISDLC-193.1 may surface as `contentHashV4 mismatch`, requiring the regex to expand (or be made version-agnostic).
- The handler assumes the verdict file is present in the worktree; if a previous orchestrator step deleted it, re-sign would synthesize the docs-only auto-approved verdict via `check-attestation-sign.sh`'s fallback — which is correct for docs but silently wrong if invoked on code.
- The handler does NOT re-spawn reviewers when content changed — that decision is deferred to the orchestrator's `FINALIZING` state machine, so a bug in that handoff could let stale reviews slip through with a re-signed envelope.

### Comparable Approaches
Most CI systems treat post-rebase attestation invalidation as terminal (operator manually re-attests). AI-SDLC's distinction is **two coordinated surfaces converging on one signer**: the orchestrator-driven `attestation-verify-mismatch.ts` handler and the operator-driven `merge-queue-rebase-recovery.md` runbook both call `scripts/check-attestation-sign.sh`, so any change to the signing semantics propagates to both.

## Theory Linkage

Supports **error-theory** (architectural side): attestation invalidation is framed as a structural-binding problem with a deterministic recovery, not an agent-judgment problem. Also supports **autonomy-theory** (graduated-autonomy): the orchestrator is granted autonomy over the mechanical re-sign + force-push-with-lease, while the operator runbook preserves the human escape hatch — same recovery, different driver, theory-aligned in that determinism handles the routine case.
