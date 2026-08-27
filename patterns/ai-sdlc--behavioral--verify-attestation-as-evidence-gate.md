# Pattern: Verify-Attestation as Evidence Gate

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CLAUDE.md (Review attestations section)
- **Lines**: in CLAUDE.md "Review attestations"
- **Quote**:
> **Attestation is required.** `/ai-sdlc execute` runs three reviewer subagents locally and writes a DSSE envelope to `.ai-sdlc/attestations/<sha>.dsse.json`. `verify-attestation.yml` posts `ai-sdlc/attestation: success/failure` (required status on `main` per AISDLC-193). Missing/invalid envelopes block merge. … New envelopes carry BOTH `contentHashV3` … AND `contentHashV4` (per-file `{path, headBlobSha}` JSON map, base-independent — survives merge-queue rebases when the PR's files don't overlap with sibling PRs; correctly rejects when a sibling PR modified the same files, because the reviewed content genuinely changed — operator must rebase + re-sign in that case…).

### Additional Occurrences

**Pre-push attestation gate** (`.husky/pre-push` → `scripts/check-attestation-sign.sh`, per CLAUDE.md "Hooks" section):
> auto-signs DSSE attestation when `<worktree>/.active-task` exists, `<worktree>/.ai-sdlc/verdicts/<task-id-lower>.json` exists, and no envelope at HEAD. Commits the envelope as a separate `chore: auto-sign attestation for <task-id>` and exits 1 with "re-run git push". Idempotent on the second push.

**Step 10 hand-off** (`commands/execute.md` line 702):
> The slash command is now responsible for ONE durable artifact at sign time: the verdict file. Everything else is the hook's job.

**verify-attestation.yml workflow**: CI-side gate that re-verifies the DSSE envelope against `.ai-sdlc/trusted-reviewers.yaml` and the actual head SHA; posts `ai-sdlc/attestation: success/failure` as a required status.

**Trusted reviewers** (`.ai-sdlc/trusted-reviewers.yaml`): ed25519 pubkey registry. Hand-rolled YAML loader in `scripts/verify-attestation.mjs` keeps verifier dependencies minimal.

**Step 11a push loop** (`commands/execute.md` lines 847-875): the push is a 2-attempt loop because the first push triggers the attestation chore commit + exit-1 (hook signs envelope, asks for re-push); the second push proceeds normally after the envelope is at HEAD.

## Pattern Description

The framework binds reviewer approval to **cryptographically signed envelopes** rather than to assistant-message claims. The flow:

1. **Step 10** (slash command): write `<worktree>/.ai-sdlc/verdicts/<task-id-lower>.json` containing aggregated reviewer verdicts. No signing yet.
2. **First `git push`** (Step 11a): pre-push hook (`check-attestation-sign.sh`) detects the verdict file + no envelope at HEAD, signs the DSSE envelope via the contributor's local ed25519 key, commits the envelope as `chore: auto-sign attestation for <task-id>`, exits 1 with "re-run git push".
3. **Second `git push`**: pre-push hook sees the envelope at HEAD, exits 0 idempotently; push proceeds to origin.
4. **`verify-attestation.yml`** (CI): re-verifies the DSSE envelope against `trusted-reviewers.yaml` and the actual head SHA. Posts `ai-sdlc/attestation: success/failure` as the required status check on `main`.
5. **Merge gate**: missing/invalid envelopes block merge regardless of any other approval signal.

The envelope contains:
- DSSE signature (ed25519)
- `contentHashV3` (`sha256("baseBlobSha -> headBlobSha")` per changed file — partially rebase-stable)
- `contentHashV4` (per-file `{path, headBlobSha}` JSON map, base-independent — survives merge-queue rebases)
- Reviewer verdicts + iteration count + harness note

If a sibling PR modifies the same files post-sign, `contentHashV4` correctly rejects (the reviewed content genuinely changed) and the operator must rebase + re-sign.

## Underlying Theory

The framework's belief: **LLM claims of "reviewed and approved" are not auditable in the long run; cryptographic envelopes are.** Without the attestation:

- A reviewer subagent's `approved: true` in the JSON envelope is just a string — anyone who could write that string could fake an approval
- Server-side verification (in `verify-attestation.yml`) cannot trust the assistant transcript; it needs a cryptographically bound artefact
- The attestation must bind to the *exact content reviewed*, not just the SHA — otherwise a sibling PR's rebase would silently change what reviewers approved

The dual-hash design (`v3` + `v4`) reflects iteration on the rebase-stability problem: v3 was rebase-fragile (any sibling change to the same file invalidated all reviews); v4 is per-file content-bound (only sibling changes to *the reviewed files* invalidate). Both ship together so legacy envelopes still verify.

The pattern moves verification *out of the assistant transcript* and into a signed artefact + CI-side verifier. The agent's "approved: true" claim is now backed by a cryptographic chain ending in a registered pubkey, not by the agent's assertion.

## Mechanism

### Structure

```
Step 10 (slash command body):
  Aggregate reviewer verdicts → write to .ai-sdlc/verdicts/<task-id-lower>.json
  Commit Task-Done chore commit (no envelope yet)

Step 11a (first push):
  git push -u origin <branch>
    └── pre-push hook chain:
        1. check-coverage.sh    (80% threshold, fails fast)
        2. check-task-moved.sh  (moves task file if needed, exits 1, re-push)
        3. check-attestation-sign.sh
              ├── verdicts file exists + no envelope at HEAD?
              │     → sign DSSE envelope with $HOME/.ai-sdlc/signing-key.pem
              │     → git add .ai-sdlc/attestations/<HEAD-sha>.dsse.json
              │     → git commit -m "chore: auto-sign attestation for <task-id>"
              │     → exit 1 ("re-run git push")
              └── envelope at HEAD → exit 0 idempotent

Step 11a (second push): proceeds normally to origin

CI (verify-attestation.yml):
  Read .ai-sdlc/attestations/<head-sha>.dsse.json
  Verify ed25519 signature against trusted-reviewers.yaml
  Verify contentHashV4 matches current file SHAs (preferred) or contentHashV3 (legacy)
  Post ai-sdlc/attestation: success | failure as required status

Merge gate (ai-sdlc/pr-ready rollup):
  attestation: success required
  → without it, merge blocked
```

### Enforcement

- The pre-push hook is mechanical (`mechanical → hook, never LLM` per `.husky/pre-push` comment)
- The hook exits 1 + asks for re-push (idempotent on second push) rather than trying to be transparent — operators see the chore commit
- `verify-attestation.yml` is a required status check on `main` (configured per AISDLC-193)
- The `CONTENTHASHV4_IGNORE_FILES` allowlist (pnpm-lock, CHANGELOG.md, …) is shared between signer and verifier so the rebase+re-sign loop doesn't fire on shared-churn files
- The verifier prefers v4 over v3 so future-dated envelopes win; legacy v3 envelopes still verify

### Variations

- **Code path** (full reviewer pipeline): three reviewer verdicts → verdict file → signed envelope → CI verify
- **Docs-only path** (AISDLC-215): `scripts/is-docs-only-changeset.mjs` reports docs-only, the hook synthesises a transient auto-approved verdicts file and signs anyway
- **CI-side fallback**: `ai-sdlc-review.yml`'s "Post Review Results" runs reviewers CI-side when local attestation is missing (subscription cost-saver fallback)
- **`/ai-sdlc rebase` re-sign** (`commands/rebase.md` Step 5): re-signs only when `preContentHash != postContentHash`, preserving the original iteration count + harness note from the pre-rebase envelope

## Cross-References

### Relies On Assumptions
- ed25519 + DSSE is a sufficient cryptographic substrate
- Operators will register their pubkeys in `trusted-reviewers.yaml` before signing
- Per-file content hashing is the right granularity for rebase-stability
- A verifier running in CI is more trusted than the agent's self-report

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook prevents editing `.ai-sdlc/**` (so the agent can't tamper with attestations or trusted reviewers)
- The CI-side verifier is on GitHub Actions infrastructure, not the agent's environment
- Pubkey registration requires a PR through normal review (`init-signing-key` onboarding PR)

### Composes With Patterns
- `ai-sdlc--behavioral--attestation-auto-sign-via-pre-push`
- `ai-sdlc--organizational--pre-push-gate-load-bearing-order`
- `ai-sdlc--organizational--merge-queue-rollup-single-required-check`
- `ai-sdlc--behavioral--re-sign-conditional-on-content-hash-change`

### Instances Across Frameworks
- **OpenSpec** has CLI-JSON contracts but no cryptographic attestation
- **Spec Kit** has no comparable attestation
- **Claude Code** has no attestation — review is interactive, not autonomous
- AI-SDLC is unique in the analyzed KB for binding reviewer approval to cryptographic envelopes

### Theory Linkage
Serves **quality-theory** (outcome-correct end): "good output" is defined by a verifiable cryptographic chain, not by the agent's claim of approval. Also serves **autonomy-theory** (graduated-autonomy): the agent can claim approval, but the framework requires a cryptographic anchor before treating the claim as binding.

## Economic Attributes
- **Cost Tier**: medium (signing key + CI workflow + dual-hash collector)
- **When to Skip**: docs-only PRs bypass via paths-ignore (free); when verdicts file is missing AND not docs-only, no-op (no envelope, merge blocked, operator runs `/ai-sdlc execute` again)
- **Tradeoff**: gains an auditable cryptographic chain for every merged PR at the cost of signing infrastructure + per-contributor key onboarding
