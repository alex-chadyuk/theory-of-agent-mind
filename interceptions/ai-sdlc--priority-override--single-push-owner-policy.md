# Interception: Single Push Owner Policy (Rebase-Resolver Does Not Push)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: priority-override
- **Target Failure Mode**: Duplicate push race — both the rebase-resolver subagent AND the slash command body push, resulting in two pushes for one rebase, double CI runs, and race conditions on the attestation re-sign step
- **Delivery Mechanism**: prompt-text declaration in rebase-resolver.md "Rule 5 — push is the slash command's job, not yours"
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 154-178
- **Quote**:
> ### Rule 5 — `--force-with-lease`, never `--force` (push is the slash command's job, not yours)
>
> You do NOT push. The slash command body (`commands/rebase.md` Step 6) is
> the sole push owner — that lets it commit any re-attestation envelope
> atomically with the rebased commits before the push hits `origin`. If
> you push from here AND the slash command pushes from there, you get
> duplicate pushes, race-conditions, and double CI runs.
>
> The single-push policy is the rule; the *contents* of the policy are
> identical to what the slash command enforces:
> ...
> The subagent verifies the rebase + resolution + verification chain succeeded and then
> returns; the slash command body owns the push.

## The Interception

### Trigger
A planned `git push` from the rebase-resolver subagent. The subagent has Bash tool access and could push; the rule explicitly forbids it.

### Redirect
The rebase-resolver returns `outcome: success` (or `escalated` / `failed`) WITHOUT pushing. The push is the responsibility of the slash command body (`commands/rebase.md` Step 6) which sees the return JSON and orchestrates the next steps.

### Mechanism
Verbal priority declaration in the agent prompt. Reinforced by the *layout* of the rebase workflow: the subagent emits `[ai-sdlc-progress] return: handing off to /ai-sdlc rebase for re-attestation + push` as its terminal step, making the handoff explicit.

The slash command body then atomically:
1. Re-signs the attestation if `contentHash` changed.
2. Force-pushes with `--force-with-lease`.

This sequencing requires the subagent NOT to push — otherwise the re-sign + push pair cannot be atomic.

## Failure Mode Analysis

### What Goes Wrong Without This
Rebase-resolver completes verify, pushes. Slash command body also pushes (it doesn't know the subagent already pushed). The second push fails (`--force-with-lease` refuses because remote moved between fetches). Or worse: first push triggers CI, second push (with re-attestation chore commit) triggers CI again. Double CI runs.

Race condition variant: re-attestation must be signed against the SAME SHA the push lands on. If the subagent pushes the rebased SHA, the slash command then signs against a NEW SHA after the chore commit lands, but the rebased SHA is already on origin without the re-attestation. Verifier rejects.

### How Common Is This Failure
The framework anticipates this from the structural design of cross-harness-aware rebase resolution. The rule is encoded in the prompt before the workflow even ships.

### Model Specificity
Agents trained on "complete the workflow" patterns will push after a successful rebase. The rule explicitly retargets them.

## Layering

### Layer Depth
Meta-priority-override. This is not a behavioral guardrail (the agent CAN push if it wanted — `git push --force-with-lease` is permitted); it's a *layer-of-responsibility* declaration that the push BELONGS to the slash command.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — the related guardrail
- `ai-sdlc--failure-mode-countermeasure--atomic-rebase-resign-push` — the structural pattern this protects
- `ai-sdlc--behavioral-guardrail--refuse-force-push-to-main-master` — sibling layer

### Guards Pattern
Guards the atomic rebase-resign-push pattern. Without single-owner push, the atomicity is impossible because the chore-commit + push sequence requires single-actor control.

### Based On Assumption
Distributed actors (subagent + slash command body) cannot atomically coordinate a re-sign + push without a single owner. The framework assigns ownership rather than coordinating.

## Effectiveness

### Evidence of Effectiveness
- Explicit declaration in the prompt with rationale.
- The example bash block in the prompt is labeled "Reference shape — DO NOT run this from the subagent."
- The return JSON's `outcome: success` is the handoff signal.

### Potential Weaknesses
- Verbal mandate; not hook-enforced. A determined subagent could push.
- The slash command body's Step 6 is *the* push owner; if step 6 has a bug, no fallback.

### Comparable Approaches
Unique within analyzed frameworks. Most frameworks don't separate the push from the resolution; AI-SDLC's distinction is the single-owner declaration backed by atomic-resign-on-push semantics.

## Theory Linkage

Supports **compliance-theory** in the structure-based direction at the orchestration level: ownership of an operation is declared by layer position, not negotiated at runtime. Supports **error-theory**: cascade prevention via single-actor control.
