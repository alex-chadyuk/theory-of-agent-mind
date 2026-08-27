# Interception: DSSE Attestation `contentHashV4` (Base-Independent, Rebase-Surviving)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Verify-attestation false rejections under merge-queue rebases — `contentHashV3` binds `baseBlobSha → headBlobSha` per file; when a sibling PR rebases the queue, the merge-base moves but the reviewed content is unchanged, and v3 incorrectly invalidates
- **Delivery Mechanism**: `contentHashV4` field added in AISDLC-193.1 with per-file `{path, headBlobSha}` (base-independent) + verifier v4-prefer / v3-fallback logic
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/verify-attestation.mjs
- **Lines**: 251-289
- **Quote**:
> // AISDLC-193.1: v4-prefer, v3-fallback. When BOTH the envelope and
> // the expected state carry contentHashV4, we check v4 ONLY (skip v3
> // entirely — v3 invalidates on every queue rebase even though the
> // reviewed content is unchanged, so consulting v3 here would
> // false-reject in the same scenario v4 was added to fix).
> ...
> const envelopeHasV4 = typeof predicate.contentHashV4 === 'string' && ...
> if (envelopeHasV4 && expectedHasV4) {
>   if (predicate.contentHashV4 !== expected.contentHashV4) {
>     return { field: 'contentHashV4', detail: 'contentHashV4 mismatch ...' };
>   }
>   ...
> } else {
>   // Legacy v3-only ... consult v3 (same as pre-AISDLC-193.1).
>   if (predicate.contentHashV3 !== expected.contentHashV3) { ... }
> }

- **File**: ai-sdlc/CLAUDE.md ("Review attestations" section)
- **Quote**: "New envelopes carry BOTH `contentHashV3` ... AND `contentHashV4` (per-file `{path, headBlobSha}` JSON map, base-independent — survives merge-queue rebases when the PR's files don't overlap with sibling PRs..."

## The Interception

### Trigger
A PR is rebased (locally or by the merge queue). The merge-base SHA changes. `contentHashV3`, which binds `baseBlobSha → headBlobSha` per file, invalidates even though the *content* the reviewers approved is unchanged. The verifier would reject pre-AISDLC-193.1.

### Redirect
The verifier prefers `contentHashV4` (base-independent) when both envelope and expected state have it. v4 only encodes the HEAD blob SHA per file; rebasing doesn't affect HEAD blob SHAs, so v4 survives.

When v4 is unavailable (legacy envelopes), falls back to v3 with ancestor walk.

### Mechanism
- Signer (`sign-attestation.mjs`) writes BOTH v3 and v4 in new envelopes.
- Verifier (`verify-attestation.mjs`) reads both, prefers v4 when present.
- `CONTENTHASHV4_IGNORE_FILES` excludes shared-churn files (`pnpm-lock.yaml`, `CHANGELOG.md`, package CHANGELOGs) on both signer and verifier sides — these change in most PRs due to tooling automation, and including them would force re-sign on every queue rebase.
- Envelope file itself is excluded via `isAttestationEnvelopePath` (`.ai-sdlc/attestations/<sha>.dsse.json`) to break the chicken-and-egg.

## Failure Mode Analysis

### What Goes Wrong Without This
Worker signs attestation at commit SHA `A`. Queue processes sibling PR which lands on main, shifting the merge-base. Queue rebases this PR. New SHA `A'` has the same content blob but different parent. `contentHashV3` (`base → head` blob transition) invalidates. Verifier rejects. Operator must re-sign and re-push. Then queue rebases again. Loop.

### How Common Is This Failure
Common during high-traffic periods. AISDLC-193.1 was added specifically to break the rebase-loop pattern. AISDLC-258 added the shared-churn exclude list to handle the secondary case where `pnpm-lock.yaml` differs trivially.

### Model Specificity
N/A.

## Layering

### Layer Depth
Meta-interception: protects the DSSE attestation pattern from its own brittleness under queue rebases. v4 is the v3 fix; the ignore-list is the v4 fix.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the sibling sign mechanism
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the order constraint that v4 binds to
- `ai-sdlc--security-countermeasure--chore-commit-allowlist` — sibling defense in the verifier

### Guards Pattern
Guards the DSSE attestation pattern's continuity under merge-queue serialisation. Reinforces the "attest content, not commits" principle.

### Based On Assumption
The reviewed *content* is what should be attested, not the *commit ancestry*. Hashing per-file HEAD blobs achieves this; hashing base→head transitions does not.

## Effectiveness

### Evidence of Effectiveness
- Provenance: AISDLC-193.1 + AISDLC-258 + the explicit framework-report section.
- Both signer and verifier apply the same ignore-list (consistency invariant).
- Backward compatible: legacy v3-only envelopes still verify via the v3 fallback path.
- Hermetic tests at `scripts/verify-attestation.test.mjs`.

### Potential Weaknesses
- v3 fallback still exists; envelopes signed pre-AISDLC-193.1 still need ancestor walks.
- The ignore-list is hand-maintained; new shared-churn files require code change on both sides.
- Sibling-PR collision on the *same* file genuinely invalidates v4 (correct rejection, but operator must re-sign).

### Comparable Approaches
Unique to AI-SDLC. No other analyzed framework has cryptographic attestation of reviewed content with rebase-stable hashing.

## Theory Linkage

Anchors **error-theory** in the architectural direction at the cryptographic layer: integrity invariants must survive operational churn (rebases, queue serialisation). Supports **quality-theory** at the outcome-correct level: attest the content the reviewers approved, not the SHA.
