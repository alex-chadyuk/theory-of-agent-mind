# Interception: Auto-Sign Attestation as Pre-Push Hook (Not LLM Responsibility)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLM-driven mechanical operations — `/ai-sdlc execute` Step 10 used to call sign-attestation inline from the slash command body, consuming model context for a purely deterministic op and coupling signing to a successful main-session turn
- **Delivery Mechanism**: `check-attestation-sign.sh` pre-push hook auto-signs when `.active-task` + verdict file exist + no envelope at HEAD
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/check-attestation-sign.sh
- **Lines**: 1-15
- **Quote**:
> # AISDLC-133: Auto-sign DSSE review attestation in the pre-push hook when
> # verdict files exist. This removes the "sign-attestation" step from the
> # LLM's responsibility per the "anything mechanical → hook/workflow, never
> # LLM" pattern (2026-05-01 design discussion).
> #
> # Why this exists: `/ai-sdlc execute` Step 10 used to drive signing inline
> # from the slash command body, which (a) consumed model context for a purely
> # deterministic operation and (b) coupled signing to a successful main-session
> # turn. Moving signing into pre-push makes it idempotent, automatic, and
> # survives session restarts...

## The Interception

### Trigger
Every `git push`. The hook checks:
- `<worktree>/.active-task` sentinel exists.
- `<worktree>/.ai-sdlc/verdicts/<task-id>.json` exists.
- No envelope at current HEAD.

When all conditions met, fires.

### Redirect
Invoke the signer (`ai-sdlc-plugin/scripts/sign-attestation.mjs`) with the verdict file. Commit the envelope as `chore: auto-sign attestation for <task-id> (AISDLC-133)`. Exit 1 with "re-push required."

Loop-prevention: if HEAD's subject already starts with `chore: auto-sign attestation for `, skip (second push of the same cycle).

Docs-only auto-approve (AISDLC-215): if no verdict file AND `is-docs-only-changeset.mjs` reports docs-only, synthesize a transient verdicts file with 3 auto-approved entries.

### Mechanism
Shell script + Node signer + idempotency check + the docs-only fallback. The signer reads the verdict file, computes `contentHashV3` + `contentHashV4`, signs DSSE envelope, writes to `.ai-sdlc/attestations/<sha>.dsse.json`. The script commits the envelope.

## Failure Mode Analysis

### What Goes Wrong Without This
Step 10 of `/ai-sdlc execute` is an LLM call to compute hashes and write JSON. The LLM:
- Burns context tokens on deterministic operation.
- May produce malformed envelopes if it forgets a field.
- Cannot recover from a mid-session crash — the unsigned worktree is stranded.

Moving to pre-push hook:
- Mechanical operation, runs every push.
- Idempotent (envelope-at-HEAD check).
- Survives session restarts.
- Docs-only fallback eliminates manual sign for the common docs-only case.

### How Common Is This Failure
Every code task. The auto-sign is the dominant path.

### Model Specificity
N/A — this is the mechanism that moves work *off* the model.

## Layering

### Layer Depth
First-order architectural countermeasure with structural sufficiency. Part of the "mechanical → hook, never LLM" design principle. Layered with:
- The verdict file (handoff signal from `/ai-sdlc execute` Step 7-8 aggregator)
- The HEAD-subject idempotency check (loop prevention from PR #168)
- The docs-only fallback (AISDLC-215 avoids manual sign for docs PRs)

### Related Interceptions
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the ordering constraint
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — sibling pre-push gate
- `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` — the content-hash that this signs

### Guards Pattern
Guards the "mechanical → hook" design principle. Reinforces the framework's commitment to extracting deterministic operations from the LLM context.

### Based On Assumption
LLM operations should be reserved for judgment-required steps. Signing an attestation is purely deterministic (hash files, write JSON) and belongs in a hook.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-133 explicit motivating design discussion (2026-05-01).
- AISDLC-135 loop-prevention from PR #168 cycling twice on AISDLC-115.6.
- AISDLC-215 docs-only auto-approve eliminates manual sign for docs.
- Hermetic test at `check-attestation-sign.test.mjs`.

### Potential Weaknesses
- The docs-only detection relies on `origin/main` reachability; offline session fails-CLOSED (correct but operationally annoying).
- Loop-prevention based on commit-subject pattern; rewriting HEAD between pushes (amend, rebase) can re-trigger.
- Skip via `AI_SDLC_SKIP_ATTESTATION_SIGN=1` — operator can bypass.

### Comparable Approaches
Unique. No other analyzed framework has DSSE attestation auto-signing in a pre-push hook.

## Theory Linkage

Anchors **externalization-theory** strongly in the prosthetic-cognition direction: signing is externalised from the LLM to a deterministic script. Supports **compliance-theory** in the structure-based direction: the signing mechanism is architectural, not requested.
