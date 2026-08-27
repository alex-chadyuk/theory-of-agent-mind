# Assumption: DSSE Attestation Is the Right Cryptographic Substrate for Review Provenance

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Review attestations" section
- **Quote**:
> **Attestation is required.** `/ai-sdlc execute` runs three reviewer subagents locally and writes a DSSE envelope to `.ai-sdlc/attestations/<sha>.dsse.json`. `verify-attestation.yml` posts `ai-sdlc/attestation: success/failure` (required status on `main` per AISDLC-193). Missing/invalid envelopes block merge. … New envelopes carry BOTH `contentHashV3` (`sha256("<baseBlobSha> -> <headBlobSha>")` per changed file — partially rebase-stable, invalidates when sibling PRs touch the same files) AND `contentHashV4` (per-file `{path, headBlobSha}` JSON map, base-independent — survives merge-queue rebases when the PR's files don't overlap with sibling PRs; correctly rejects when a sibling PR modified the same files, because the reviewed content genuinely changed — operator must rebase + re-sign in that case, see `docs/operations/merge-queue-rebase-recovery.md`).

### Supporting Evidence
- **File**: framework report — Quality Assurance Model #3
> DSSE attestation envelope (`.ai-sdlc/attestations/<sha>.dsse.json`): signed at dev time by an ed25519 key registered in `.ai-sdlc/trusted-reviewers.yaml`. Carries BOTH `contentHashV3` … AND `contentHashV4` …

- **File**: `.ai-sdlc/trusted-reviewers.yaml` — ed25519 pubkey registry.

- **File**: `scripts/verify-attestation.mjs` — DSSE attestation verifier with hand-rolled YAML loader.

## The Assumption

The framework assumes DSSE (Dead Simple Signing Envelope) is the right cryptographic substrate for binding "this content was reviewed by these reviewers" to a specific SHA. Every successful local `/ai-sdlc execute` produces a DSSE envelope signed by the operator's ed25519 key; `verify-attestation.yml` verifies the envelope against the registered trusted-reviewers pubkey before allowing merge. The framework treats this as the *cryptographic ground truth* for review provenance.

## Why This Is an Assumption

The alternative is to trust the GitHub review API (less rigorous, no per-file binding), or to trust a CI-side reviewer (re-runs the same review on every push, expensive). AI-SDLC chose DSSE because (a) the envelope cryptographically binds reviewer identity to content state, (b) the contentHashV3 / contentHashV4 pair is rebase-aware (signed envelope survives sibling-PR rebases when files don't overlap), and (c) the trusted-reviewers registry is a small explicit YAML file rather than an opaque GitHub setting. The hand-rolled YAML loader in `verify-attestation.mjs` is deliberate — minimising dependencies on the load-bearing verifier. The framework also evolved through TWO content-hash schemes (v3 then v4) — v4 (per-file `{path, headBlobSha}` JSON map) was added in AISDLC-193.1 specifically to survive merge-queue rebases. The schema iteration shows the framework took the bet seriously enough to refine it.

## Implications

- A separate `init-signing-key` command exists; operators generate a per-machine ed25519 key.
- `.ai-sdlc/trusted-reviewers.yaml` is hand-edited; adding a new reviewer requires explicit operator action.
- Remote agents are read-only (CLAUDE.md "Remote agents") in part *because* they don't have the signing key — the cryptographic substrate is local-only.
- The attestation envelope file is excluded from its own content hash (`CONTENTHASHV4_IGNORE_FILES` excludes shared-churn files like `pnpm-lock.yaml`, `CHANGELOG.md`) — calibrating the hash for typical PR composition.
- The pre-push hook auto-signs the envelope when missing — automating the cryptographic step so operators don't think about it.
- v3 and v4 both ship; the verifier prefers v4 when present and falls back to v3 for legacy envelopes — backward compatibility commitment.

## Dependencies and Conflicts

### Depends On
- Operators not exfiltrating the signing key.
- The trusted-reviewers registry being curated trustworthily.
- DSSE's ed25519 verification being free of relevant CVEs.

### Conflicts With
- Frameworks that trust the GitHub review UI as the system of record.
- CI-side-only review patterns (no local cryptographic step).
- The Charter's "Out of Scope: hosted services" — DSSE keeps signing local, which aligns.

### Related Patterns
- Cryptographic-substrate-as-ground-truth pattern.
- Per-file content hashing (v4) as rebase-stable binding.
- Local-signing / CI-verification asymmetry.

### Related Interceptions
- `verify-attestation.yml` is the structural interception against unattested merges.
- The `.husky/pre-push` `check-attestation-sign.sh` auto-signs envelopes pre-push — an interception against "operator forgets to sign."

### Theory Linkage
Linked to the **quality theory** — quality is *cryptographically* verifiable, not just process-correct. Linked to the **autonomy theory** — local signing is what makes graduated autonomy possible: the framework can trust a remote operator's attestation because the signature is cryptographic, not policy-claim.
