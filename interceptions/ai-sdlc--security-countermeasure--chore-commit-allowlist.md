# Interception: Chore-Commit Allowlist in verify-attestation.mjs

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Malicious chore-commit smuggling — `/ai-sdlc execute` Step 10 signs the attestation at the dev commit SHA, then a chore commit lands on top (attestation file + task-move). Without an allowlist, an attacker could land malicious code in a chore commit and have the stale dev-commit attestation pass verification.
- **Delivery Mechanism**: `findChoreCommitViolations()` in `scripts/verify-attestation.mjs` checks the diff `<subject>...<PR_HEAD>` against an anchored regex allowlist
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/verify-attestation.mjs
- **Lines**: 391-438
- **Quote**:
> /**
>  * Path patterns the chore commit (the diff between the envelope's subject
>  * SHA and PR HEAD) is allowed to touch. Anything outside this allowlist
>  * causes the verifier to reject with `unexpected chore commit content`.
>  *
>  * Why: `/ai-sdlc execute` Step 10 lands the dev commit, signs against it,
>  * THEN adds a chore commit on top ... But if a chore commit
>  * also modified `.ts` source code, the dev-commit's stale attestation
>  * would silently bypass review for that source change. Allowlist closes
>  * the gap (this is the AISDLC-76 chore-commit allowlist, restored after
>  * AISDLC-84 inadvertently dropped it).
>  */
> const CHORE_COMMIT_PATH_ALLOWLIST = [
>   /^\.ai-sdlc\/attestations\/[^/]+\.dsse\.json$/,
>   /^backlog\/(tasks|completed)\/.+\.md$/,
> ];

## The Interception

### Trigger
CI runs `verify-attestation.yml`. The verifier matches the envelope's subject SHA against PR HEAD. The diff `<subject>...<head>` represents the chore commit(s) layered on top of the signed dev commit.

### Redirect
Use `git diff --name-only --no-renames` to enumerate changed paths. Each path must match one of two regexes:
- `^\.ai-sdlc/attestations/[^/]+\.dsse\.json$` (the attestation envelope itself)
- `^backlog/(tasks|completed)/.+\.md$` (the backlog task move)

Anything else → reject with `unexpected chore commit content: chore commit modifies non-allowlisted path(s): ...`

### Mechanism
- Anchored regexes against forward-slash-normalized paths.
- `--no-renames` flag: rename FROM source TO destination shows as add+delete, so a malicious rename FROM `src/foo.ts` TO `backlog/tasks/foo.md` shows as `D src/foo.ts` and gets caught.
- `core.quotepath=false` ensures unicode paths come back as raw UTF-8 (AISDLC-92).

## Failure Mode Analysis

### What Goes Wrong Without This
Attacker (or buggy code path) lands a chore commit that adds `src/backdoor.ts` alongside the attestation file. The dev-commit's attestation was signed before the chore landed, so the `contentHashV3/V4` matches *the dev commit's content*, which doesn't include `src/backdoor.ts`. The verifier matches on subject SHA and passes. The PR merges with unreviewed source code.

The allowlist closes this gap by requiring the chore-commit diff to ONLY touch allowlisted paths.

### How Common Is This Failure
The framework anticipates this as the canonical "chore-commit smuggling" attack. AISDLC-76 is the original AC; AISDLC-84 inadvertently dropped the check; AISDLC-85 restored it.

### Model Specificity
N/A — verifier-layer enforcement.

## Layering

### Layer Depth
Meta-security-countermeasure: protects the DSSE attestation pattern's threat model. The attestation itself proves "this content was reviewed"; the chore-commit allowlist proves "no unreviewed content was added between sign and PR HEAD."

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` — the parent pattern this protects
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the sign mechanism whose blast radius is bounded
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — the mechanism that adds the second allowlisted path

### Guards Pattern
Guards the cryptographic attestation pattern from chore-commit smuggling. Reinforces the threat-model/agent-adversarial position.

### Based On Assumption
Chore commits between sign and PR HEAD are predictable (attestation envelope + task move) and can be enumerated. Anything outside the enumeration is suspicious.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-76 (original), AISDLC-84 (regression), AISDLC-85 (restored) — explicit version history.
- AISDLC-92 fix for unicode paths (core.quotepath=false).
- Hermetic tests at `scripts/verify-attestation.test.mjs`.
- Surfaces up to 3 violating paths in the rejection reason.

### Potential Weaknesses
- The allowlist is fixed (2 regexes). New legitimate chore-commit shapes require code change.
- Relies on the verifier's subject-SHA matching being correct — if the subject SHA matches a non-dev commit, the allowlist applies to the wrong diff range.
- The `--no-renames` flag is necessary; without it a rename attack would bypass.

### Comparable Approaches
Unique. No other analyzed framework has cryptographic attestation with chore-commit allowlist.

## Theory Linkage

Anchors **threat-model/agent-adversarial** at the cryptographic level: even when attestation is correct, the post-sign window is treated as a threat surface. Supports **error-theory** at the architectural level: each defense layer must be reasoned against its specific attack.
