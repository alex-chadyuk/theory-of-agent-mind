# Interception: SessionStart Hook Injects Governance Context

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Context-loss on session boundary — operator starts a Claude Code session in the project, but without explicit injection the model has no governance context (role, goal, blocked actions, blocked paths, pre-commit checklist) and proceeds with default behavior
- **Delivery Mechanism**: `session-start.js` hook returning `hookSpecificOutput.additionalContext` with structured governance block
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/session-start.js
- **Lines**: 128-159
- **Quote**:
> let context = `## AI-SDLC Governance Active
>
> **Role:** ${role}
> **Goal:** ${goal}
>
> ### Constraints
> - Maximum files per change: ${maxFiles}
> - Tests required: ${requireTests}`;
>
> if (blockedPaths.length > 0) {
>   context += `\n- Blocked paths: ${blockedPaths.join(', ')}`;
> }
>
> context += `
>
> ### Blocked Actions (NEVER execute these)
> ${blockedActions.map((a) => `- \`${a}\``).join('\n')}
>
> ### Pre-Commit Checklist
> Before EVERY commit, run these and fix any failures:
> 1. \`pnpm build\` — TypeScript compilation
> 2. \`pnpm test\` — All tests must pass
> 3. \`pnpm lint\` — No lint errors
> 4. \`pnpm format:check\` — Run \`pnpm format\` to fix
> ...
> **NEVER merge PRs. Only humans merge.**
> **NEVER close issues or PRs.**
> **NEVER force push.**${reviewPolicySummary}`;

## The Interception

### Trigger
Claude Code session starts (operator runs `claude` or invokes a slash command in the project). The harness fires `SessionStart` hooks.

### Redirect
Inject `additionalContext` containing:
- Role and goal from `agent-role.yaml`
- Constraints (maxFiles, requireTests)
- Blocked paths (glob list)
- Blocked actions (NEVER execute)
- Pre-commit checklist (build, test, lint, format)
- Three NEVERs (merge, close, force-push) — bold for emphasis
- Setup warnings (vitest-without-coverage, .env-with-spaces, etc.)
- Conditional review-policy pointer

### Mechanism
Hook script reads `.ai-sdlc/agent-role.yaml`, formats markdown, returns via `hookSpecificOutput.additionalContext`. The harness injects the markdown into the model's session context. Fail-safe: silent exit on any error so the session is never blocked.

## Failure Mode Analysis

### What Goes Wrong Without This
Operator opens a session, asks the model to "fix the bug in `.github/workflows/ci.yml`." Without governance context the model edits the workflow file. PreToolUse hook denies, but the model still has to learn the rule the hard way (via the denial). Multiple deny cycles before the model learns. Context-loss across sessions means relearning every time.

### How Common Is This Failure
Every session would experience this without injection. The framework treats SessionStart context as load-bearing.

### Model Specificity
General. Any agent without injected governance starts from defaults.

## Layering

### Layer Depth
First-order attention-director. Layered with:
- `subagent-start.js` for subagents (tighter context)
- `SKILL.md` with `autoContext: true` (duplicate path)
- `CLAUDE.md` operator manual (additional reading)
- `MCP get_governance_context` tool (on-demand fallback)

### Related Interceptions
- `ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt` — subagent counterpart
- `ai-sdlc--attention-director--skill-autocontext-load-on-session-start` — skill-based duplicate
- `ai-sdlc--attention-director--mcp-get-governance-context-fallback` — on-demand path

### Guards Pattern
Guards the context-injection organizational pattern at the session boundary. Ensures the model starts with governance loaded.

### Based On Assumption
Session boundaries are stateless; governance must be re-injected. The injection content must be small enough to fit in a few hundred tokens (it is) and structured enough to reference (markdown sections).

## Effectiveness

### Evidence of Effectiveness
- Hermetic test at `session-start.test.mjs`.
- Setup-warning detection (vitest-without-coverage, .env issues) is explicit value-add beyond the YAML reading.
- Fail-safe behavior: parse error → silent exit (never blocks session).

### Potential Weaknesses
- Context can be diluted in long sessions (the injection is at the top of the conversation; later messages may drown it).
- Conditional surfaces (review-policy pointer only if file exists) — operators may be surprised when behaviour differs across projects.

### Comparable Approaches
Claude Code's "invisible scaffolding" is the platform-level equivalent. AI-SDLC's contribution is the *project-specific* injection with full governance context from YAML.

## Theory Linkage

Anchors **externalization-theory** in the prosthetic-cognition direction: governance lives in YAML, gets injected at session start, the model doesn't carry it across sessions. Supports **compliance-theory** structure-based: context is delivered mechanically, not requested.
