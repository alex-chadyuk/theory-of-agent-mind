# Interception: Hook Deny Overrides Prompt Instruction (Mechanical > Verbal)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: priority-override
- **Target Failure Mode**: Slash command + agent prompt drift — a slash command body or agent prompt requests a Bash command that is blocked at the hook layer, and the agent loops trying to execute it because the prompt says it's required
- **Delivery Mechanism**: implicit precedence — PreToolUse hook `permissionDecision: 'deny'` is mechanical and unbypassable; prompt instructions are advisory
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: knowledge-base/frameworks/ai-sdlc.md "Instruction Priority Scheme"
- **Lines**: 338-349
- **Quote**:
> There is no single explicit precedence declaration; precedence is encoded by **layer** with deterministic enforcement winning over advisory text:
> 1. **Husky pre-push gates (load-bearing order documented)** — `set -euo pipefail` aborts on first failure...
> 2. **PreToolUse + PermissionRequest hooks** — regex match against `agent-role.yaml` `blockedActions` denies the tool call before it runs.
> 3. **Agent prompt "Hard rules — NEVER violate"** — verbatim duplication across `agents/developer.md`, the `execute.md` slash command body, the SKILL document, and the SubagentStart hook context.
> ...
> When two layers contradict (e.g., a slash command says "use `--force-with-lease`" but `agent-role.yaml` `blockedActions` says `git push --force*`), the hook deny wins because it's mechanical. The slash commands therefore are written with awareness of the deny patterns (`/ai-sdlc rebase` carefully avoids `--force` and uses `--force-with-lease` exclusively).

## The Interception

### Trigger
A tool invocation that matches a `blockedActions` regex in `agent-role.yaml`, regardless of what prompt or instruction asked for the invocation. The hook fires before the tool is executed; the prompt's intent is irrelevant at this layer.

### Redirect
Hook returns `permissionDecision: 'deny'` with a `permissionDecisionReason` that names the matched pattern. The agent sees the denial and must either:
- Abandon the operation.
- Use the explicit alternative (e.g., `--force-with-lease` instead of `--force`).
- Escalate to the operator.

### Mechanism
Implicit precedence by layer ordering. The framework does not declare "rule X overrides rule Y" — instead, it makes the lower-priority layer mechanically incapable of overriding the higher-priority one. The slash commands are *written with awareness* of the hook patterns to avoid contradiction (a soft form of priority enforcement).

## Failure Mode Analysis

### What Goes Wrong Without This
Imagine a hypothetical inversion: prompt says "force-push", hook says "deny force-push", and the conflict resolves in the prompt's favor. The agent would loop:
- Tries `git push --force`.
- Hook denies.
- Re-reads prompt, sees "force-push required."
- Retries.

Net: infinite loop, no progress, operator must intervene.

### How Common Is This Failure
The framework anticipates this from the structural layering. The fact that slash commands are written *to avoid* triggering the deny patterns (rather than relying on the deny to catch them) suggests the framework expects this to be common.

### Model Specificity
General. Any agent following multi-source instructions will hit contradictions; the framework's layered enforcement determines which source wins.

## Layering

### Layer Depth
Meta-priority-override: this is not a single interception but the *organising principle* that determines which interception wins in case of conflict. Specifically:
1. Pre-push hooks (husky)
2. PreToolUse + PermissionRequest hooks (Claude Code)
3. Agent prompt hard rules
4. SessionStart / SubagentStart hook injection
5. CLAUDE.md operator manual
6. SKILL autoContext
7. RFCs + spec.md
8. Operations runbooks

### Related Interceptions
- All `blockedActions`-enforced guardrails (never-merge, never-close, never-delete-branches, never-destructive-git, never-force-push)
- All `blockedPaths`-enforced guardrails (`.ai-sdlc/**`, `.github/workflows/**`)
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order`

### Guards Pattern
Guards the entire enforcement architecture against prompt-vs-hook contradictions. Without this implicit ordering, the framework's verbal rules and structural rules could deadlock.

### Based On Assumption
Mechanical enforcement is strictly more reliable than verbal instruction. Therefore precedence flows from mechanism to text, not the reverse. Slash commands and agent prompts are co-designed to never request a denied action — the layering ensures they cannot *succeed* even if they did.

## Effectiveness

### Evidence of Effectiveness
- The framework's own report explicitly articulates this precedence (frameworks/ai-sdlc.md "Instruction Priority Scheme").
- Slash commands are co-designed: `/ai-sdlc rebase` uses `--force-with-lease` exclusively to avoid triggering the deny.
- Hermetic tests on the hooks cover the deny path.

### Potential Weaknesses
- Implicit rather than declared — a future contributor adding a new prompt rule might not understand the precedence.
- The `--force-with-lease` example shows the layering tension: the hook pattern `git push --force*` actually matches `--force-with-lease`, but the slash command body relies on a permission carve-out at a different layer. This is a documented fragile spot.

### Comparable Approaches
Most frameworks declare precedence explicitly (Claude Code's "system reminders override user input" or Spec Kit's "constitution as anchor"). AI-SDLC is distinctive in encoding precedence by *layer position* rather than declaration.

## Theory Linkage

Anchors **compliance-theory** strongly in the structure-based direction: the framework refuses to rely on prompt precedence and instead encodes priority in the layer architecture. This is consistent with the framework's overall preference for "mechanical → hook, never LLM."
