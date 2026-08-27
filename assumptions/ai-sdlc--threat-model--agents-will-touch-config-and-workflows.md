# Assumption: Agents Will Attempt to Modify CI Configuration and Governance Files

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/agent-role.yaml`
- **Lines**: 18-23
- **Quote**:
> constraints:
>   maxFilesPerChange: 15
>   requireTests: true
>   blockedPaths:
>     - '.github/workflows/**'
>     - '.ai-sdlc/**'

### Supporting Evidence
- **File**: `ai-sdlc-plugin/hooks/enforce-blocked-actions.js`, Lines 86-110 — Write/Edit enforcement against `blockedPaths`.

- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 125-126
> The PreToolUse hook will refuse `Write`/`Edit` on `.ai-sdlc/**`, `.github/workflows/**` and any path outside the worktree that isn't in `permittedExternalPaths`. Don't try to bypass it — it's a hard governance rule.

- Hard rule 5 verbatim in `developer.md`, `execute.md`, `rebase-resolver.md`, `refinement-reviewer.md`.

## The Assumption

The framework models agents as actively likely to attempt edits in `.ai-sdlc/**` (governance) and `.github/workflows/**` (CI), based on the LLM's natural tendency to "fix" or "improve" anything in the source tree that looks editable. The mitigation is a glob-based deny list in `agent-role.yaml` enforced by the PreToolUse hook. The framework predicts the agent will *try* (and prompts call out "Don't try to bypass it"), so the deny list is hard.

## Why This Is an Assumption

The alternative — "agents respect implicit scope" — was empirically rejected. The framework explicitly names two path patterns it expects agents to want to modify and blocks them at the hook layer. The prose ("Don't try to bypass it — it's a hard governance rule") tells us the framework expects an agent might try, perhaps reasoning "this YAML is wrong, let me update it." The hook is the structural deterrent. Two paths get this treatment specifically: CI workflows (because modifying them could disable verify-attestation or other gates) and `.ai-sdlc/**` (because modifying agent-role.yaml could lower the agent's own constraints — the most direct expression of the agent-adversarial threat model).

## Implications

- `blockedPaths` lives in `agent-role.yaml` — declarative, the hook reads it dynamically.
- The PreToolUse hook applies blockedPaths to every Write/Edit tool call.
- `validateAgentOutput()` re-checks blockedPaths against `filesChanged` post-hoc — a second-layer validator.
- Tasks that legitimately need cross-repo writes must declare `permittedExternalPaths` in frontmatter; the hook then walks up from cwd to find the active task's allowlist.
- The fact that blockedPaths is at agent-role-level (not per-task) is itself a defence — a task author cannot loosen the constraint by editing their task file.

## Dependencies and Conflicts

### Depends On
- Glob-pattern matching being correctly implemented in the hook (the framework hand-rolled `matchGlob` for this).
- The hook firing reliably on every Write/Edit tool call.
- Operators not setting `CLAUDE_PROJECT_DIR` incorrectly (would skew the path resolution).

### Conflicts With
- Frameworks that grant agents full repo write capability and trust them to respect scope.

### Related Patterns
- Glob-allowlist / glob-denylist as the canonical path-policy pattern.
- Hook-as-deterministic-enforcer of declared scope.
- Per-task allowlist (`permittedExternalPaths`) for legitimate cross-repo cases.

### Related Interceptions
- The PreToolUse hook's `enforceWriteEdit()` function returns a deny decision when the path matches a blocked glob.
- The `validateAgentOutput()` post-hoc check is the second layer.

### Theory Linkage
Linked to the **threat-model** (agent-adversarial): the framework anticipates an agent trying to modify its own constraints and pre-blocks the path. Linked to the **compliance theory**: structural constraint (hook denial) is treated as more reliable than prose rule alone.
