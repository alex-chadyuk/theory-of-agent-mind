# Interception: Remote Agents (`/schedule`) Are Read-Only By Design

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Remote-sandbox abuse — CCR remote sandboxes invoked via `/schedule` have no signing key, no plugin install, no worktree, no operator filesystem; allowing them to dispatch `/ai-sdlc execute` or sign attestations would produce envelopes the trusted-reviewers chain cannot verify and bypass the signing-key isolation
- **Delivery Mechanism**: explicit policy declaration in `CLAUDE.md` enumerating acceptable vs prohibited operations + the structural fact that remote sandboxes lack signing keys
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc/CLAUDE.md ("Remote agents (`/schedule`) — read-only by design")
- **Quote**:
> CCR remote sandboxes have no signing key, no plugin install, no worktree, no operator filesystem. Treat them as read-only.
>
> **Acceptable**: PR/backlog status surveys, cron metric digests, Slack workflows, CI run-list / flake detection.
> **Prohibited**: `/ai-sdlc execute`, signing-key flows, plugin subagents (`developer`, `code-reviewer`, etc.), worktree ops, sibling-repo writes.
>
> If a `/schedule` task needs real code work, have it file a backlog task or GitHub issue describing the work — a local Claude Code session picks it up.

## The Interception

### Trigger
A remote agent (`/schedule` task) is configured to perform an operation. The policy classifies operations as acceptable or prohibited based on whether they require local-only resources (signing keys, worktree, plugin, operator filesystem).

### Redirect
Acceptable operations: read-only queries (PR/backlog status, CI flake detection, Slack workflows). Prohibited operations must instead file a backlog task or issue describing the work, which a local Claude Code session executes.

### Mechanism
Two-layer defense:
1. **Policy declaration**: `CLAUDE.md` operator manual + RFC-0015 explicit prohibition.
2. **Structural fact**: remote sandboxes don't have the signing key in `.ai-sdlc/trusted-reviewers.yaml`, so any envelope they produce fails signature verification at the verifier.

The structural defense is the load-bearing one — even if policy is bypassed, the resulting envelope is rejected.

## Failure Mode Analysis

### What Goes Wrong Without This
Operator schedules `/ai-sdlc execute AISDLC-300` on the remote sandbox to "work overnight." The remote agent runs `/ai-sdlc execute`. It tries to sign an attestation — no signing key, signer fails. Or worse: it produces an unsigned envelope that the verifier rejects. PR opens but cannot merge. Operator wakes up to a stranded PR.

The framework defends by clearly marking remote agents as out-of-scope for dispatch flows.

### How Common Is This Failure
The framework anticipates this from the autonomous-orchestrator design. Investment in explicit policy documentation reflects expected operator attempts.

### Model Specificity
N/A — operator-policy and signing-key isolation.

## Layering

### Layer Depth
Meta-security-countermeasure with structural backstop. The policy is the *attentional* defense; the missing signing key is the *structural* defense. Layered with:
- `.ai-sdlc/trusted-reviewers.yaml` ed25519 pubkey registry
- DSSE envelope signature verification
- Local-only `.active-task` sentinel

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — would fail on remote (no key)
- `ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement` — server-side verifier check

### Guards Pattern
Guards the autonomous-execution pattern from being dispatched to environments lacking the trust anchors. Reinforces the signing-key-as-trust-root principle.

### Based On Assumption
Trust anchors (signing keys, registered pubkeys) are operator-local. Operations requiring trust must run where the trust lives.

## Effectiveness

### Evidence of Effectiveness
- Explicit policy declaration in CLAUDE.md.
- Structural enforcement via signing-key isolation (defense-in-depth).
- Acceptable-operations list gives the operator a positive path (read-only ops + filing tasks for code work).

### Potential Weaknesses
- Policy is verbal; doesn't structurally prevent the operator from scheduling prohibited operations.
- The structural backstop (missing signing key) means the operation may run partially before failing — wasting cycle time.

### Comparable Approaches
Unique. No other analyzed framework has a remote-agent policy with cryptographic backstop.

## Theory Linkage

Anchors **threat-model/environment-adversarial** at the remote-sandbox boundary. Supports **autonomy-theory** at the trust-locality level: trust is tied to filesystem state, not roaming.
