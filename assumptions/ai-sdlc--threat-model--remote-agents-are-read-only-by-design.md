# Assumption: Remote/Scheduled Agents Cannot Be Trusted with Write Capability

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Remote agents (`/schedule`) — read-only by design" section
- **Quote**:
> CCR remote sandboxes have no signing key, no plugin install, no worktree, no operator filesystem. Treat them as read-only.
>
> **Acceptable**: PR/backlog status surveys, cron metric digests, Slack workflows, CI run-list / flake detection.
> **Prohibited**: `/ai-sdlc execute`, signing-key flows, plugin subagents (`developer`, `code-reviewer`, etc.), worktree ops, sibling-repo writes.
>
> If a `/schedule` task needs real code work, have it file a backlog task or GitHub issue describing the work — a local Claude Code session picks it up.

### Supporting Evidence
- The DSSE attestation envelope requires a local ed25519 signing key (`scripts/init-signing-key.mjs`); remote agents are explicitly out of scope for signing.
- `trusted-reviewers.yaml` registers per-machine pubkeys.

## The Assumption

AI-SDLC assumes remote-agent execution environments (Claude Code Remote, scheduled jobs, CI-side AI runs) are *fundamentally* less trustworthy than the operator's local machine — not because they're malicious, but because they lack the operator-controlled trust substrate (signing key, plugin install, worktree filesystem). The framework restricts remote agents to read-only operations (status surveys, digests, monitoring) and forces any real code work back to a local session.

## Why This Is an Assumption

The alternative is to trust remote agents with the same capabilities as local ones — sign attestations remotely, dispatch developer subagents, write to sibling repos. AI-SDLC explicitly rejects this. The framework's reasoning: cryptographic identity is tied to a local signing key, and a remote environment that doesn't have that key cannot produce verifiable attestations. The framework doesn't try to extend the trust boundary to include remote environments; instead it draws the boundary at the operator's machine and routes any work that needs the trust substrate back through that boundary. This is `hard-requirement` because the architecture (signing-key-on-laptop, attestation-verifies-pubkey, verify-attestation.yml-rejects-missing) makes remote work cryptographically impossible, not just policy-forbidden.

## Implications

- Scheduled / `/schedule` agents are restricted to read-only data flows.
- Remote agents that discover real work file a backlog task or GitHub issue — they don't act on it.
- The signing key never leaves the operator's local machine.
- `verify-attestation.yml` cryptographically rejects envelopes signed by unknown keys, which forecloses remote signing without explicit pubkey registration.
- The framework's automation surface is bounded by local execution — autonomous loops run via `/ai-sdlc orchestrator-tick` on the operator's machine, not on a hosted cron service.

## Dependencies and Conflicts

### Depends On
- The operator's local machine being a more trusted environment than remote ones (a security claim).
- Cryptographic key isolation actually being preserved on the local machine.

### Conflicts With
- Frameworks that operate as hosted SaaS (the Charter explicitly excludes this).
- Adopter use-cases that need 24/7 autonomous operation without an operator-machine bottleneck.

### Related Patterns
- Capability-bounded-by-trust-substrate pattern.
- File-task-back-to-local pattern (remote agents enqueue, local agents execute).
- Read-only-by-default for foreign execution environments.

### Related Interceptions
- The signing key's locality is itself an interception against remote escalation.
- `verify-attestation.yml` cryptographically rejects remote-signed envelopes (unless the key is explicitly registered).

### Theory Linkage
Linked to the **threat-model** (environment-adversarial): the framework treats remote execution as a potentially-hostile environment whose trust assumptions don't extend to write capability. Linked to the **autonomy theory** — autonomy is bounded by the trust substrate; environments without it operate at a lower autonomy tier.
