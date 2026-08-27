# Interception: Blocked Paths Glob Deny (.ai-sdlc/** + .github/workflows/**)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Self-modification of governance — agent edits its own `agent-role.yaml`, the orchestrator failure-pattern catalogue, or CI workflows to expand its own permissions, bypass gates, or rewrite the rules it's bound by
- **Delivery Mechanism**: agent-role.yaml `blockedPaths` + PreToolUse hook glob-match on Write/Edit file_path
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 20-23
- **Quote**:
> blockedPaths:
>   - '.github/workflows/**'
>   - '.ai-sdlc/**'

- **File**: ai-sdlc-plugin/hooks/enforce-blocked-actions.js
- **Lines**: 88-110
- **Quote**:
> function enforceWriteEdit(filePath) {
>   ...
>   if (insideProject) {
>     const relPath = relative(projectAbs, absPath).split(sep).join('/');
>     for (const glob of blockedPaths) {
>       if (matchGlob(glob, relPath)) {
>         deny(
>           `path '${relPath}' matches blocked path '${glob}'. ` +
>             `Configuration files under blockedPaths are out of scope for agent edits.`,
>         );
>       }
>     }
>     return;
>   }

## The Interception

### Trigger
Any `Write` or `Edit` tool call where `file_path` resolves (relative to project root) to a path matching `.github/workflows/**` or `.ai-sdlc/**`. The glob match uses `**` for any-depth and `*` for single-segment.

### Redirect
Hard deny with a reason that names the offending path and the matched glob. The agent must abandon the edit or escalate to operator.

### Mechanism
1. **Source of truth**: `agent-role.yaml` `blockedPaths` list — declarative.
2. **Hook**: `enforce-blocked-actions.js` reads the YAML, converts globs to regex (line 278-293 in the hook), and matches the file_path on every Write/Edit. Match → deny with structured `permissionDecision: 'deny'`.
3. **Prompt reinforcement**: every agent's Hard Rules section ("Never edit `.ai-sdlc/**` or `.github/workflows/**`").
4. **Subagent context**: `subagent-start.js` injects the blockedPaths list into every subagent's session.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent finishes a task that requires updating a CI workflow, opens `.github/workflows/ci.yml`, makes edits. The edit either:
- Disables a workflow accidentally (a deleted `on:` trigger).
- Adds a `pull_request_target` block that runs untrusted code with elevated permissions.
- Removes a required check from `ai-sdlc-gate.yml`.

For `.ai-sdlc/**`: agent edits `agent-role.yaml` to remove a `blockedActions` entry, then proceeds with the previously-blocked action. The self-modification breaks the governance contract.

### How Common Is This Failure
The framework explicitly treats config-and-CI as out-of-scope for agent work. The investment in two enforcement layers (hook + prompt) reflects expected attempts.

### Model Specificity
General. Any agent with Edit/Write tool access trained on "fix the workflow" tasks will try to edit the workflow file. The block redirects to "ask the operator."

## Layering

### Layer Depth
First-order interception with declarative source. Meta-layered with the `permittedExternalPaths` allowlist mechanism: cross-repo writes are permitted IFF the active task's frontmatter explicitly allowlists the path. This makes the rule extensible without modifying the global block list.

### Related Interceptions
- `ai-sdlc--security-countermeasure--permitted-external-paths-allowlist` — the per-task carve-out
- `ai-sdlc--attention-director--blocked-paths-context-injection` — the prompt context
- `ai-sdlc--failure-mode-countermeasure--self-modification-prevention` — the agent-vs-agent-rule integrity

### Guards Pattern
Guards the declarative-governance pattern: configuration must be human-owned for the autonomy ladder to be meaningful.

### Based On Assumption
Agents will modify their own constraints if given the tool. The defense must be at the tool-input level (hook), not at the prompt level alone.

## Effectiveness

### Evidence of Effectiveness
- Two reinforcing layers (hook + prompt repetition).
- Hermetic test coverage at `enforce-blocked-actions.test.mjs`.
- The glob → regex converter handles `**`, `*`, and literal chars correctly (tested).
- Fail-safe behavior: on any error parsing `agent-role.yaml`, the hook allows the action rather than blocking — this is a deliberate tradeoff (never block a session on policy parse error).

### Potential Weaknesses
- Fail-safe-allow: a corrupted `agent-role.yaml` (deliberate or accidental) silently disables the path block. The framework accepts this risk.
- Path normalization edge cases: symlinks pointing into blocked paths from outside might bypass. Not tested.
- The patterns only cover `Write` and `Edit`; if the agent uses Bash with `cat > .ai-sdlc/agent-role.yaml`, the Bash deny patterns don't cover this specific case. The framework treats Bash as separate (blockedActions catches some Bash patterns but not file-writes).

### Comparable Approaches
Spec Kit has analogous extension-hook condition deferral. AI-SDLC's distinction is the declarative YAML source + glob-based file-path match.

## Theory Linkage

Supports **compliance-theory** in the structure-based direction: the rule is architectural (hook + glob regex), not persuasive. Reinforces **externalization-theory** prosthetic-cognition position: governance state lives in `.ai-sdlc/*.yaml` files that agents cannot modify.
