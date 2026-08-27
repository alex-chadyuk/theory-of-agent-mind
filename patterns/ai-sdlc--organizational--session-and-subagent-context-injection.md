# Pattern: Session-Start + Subagent-Start Context Injection

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/hooks/subagent-start.js (declared in plugin.json)
- **Lines**: from framework report `ai-sdlc.md` lines 232-241
- **Quote**:
> | `hooks/session-start.js` | SessionStart | session start | Reads `.ai-sdlc/agent-role.yaml`; emits `additionalContext` containing role/goal/constraints/blockedActions/blockedPaths + pre-commit checklist + "NEVER merge / close / force-push" trio + setup warnings (vitest-without-coverage, .env-with-spaces). |
> | `hooks/subagent-start.js` | SubagentStart | subagent spawn | Injects a TIGHTER governance context into subagents (no pre-commit checklist; just the hard rules + blocked paths/actions + cross-repo permittedExternalPaths note). Exists separately because SessionStart hooks do NOT fire for subagents. |

### Additional Occurrences

**Why two hooks** (framework report `ai-sdlc.md` line 354):
> Explicit comment: "SessionStart hooks do NOT fire for subagents" (verified in claude-code source `runAgent.ts:532-543`).

**Context channels** (framework report `ai-sdlc.md` lines 351-360):
> - **SessionStart**: parses agent-role.yaml, emits structured `additionalContext` with role, goal, constraints, blocked paths, blocked actions, the four NEVER trio (merge/close/force-push), pre-commit checklist, dev-tool setup warnings…
> - **SubagentStart**: tighter context — drops the pre-commit checklist (subagents don't drive lifecycle) but keeps the six hard rules and `permittedExternalPaths` advisory.
> - **Skill autoContext**: triggers automatic load at session start; duplicates much of the SessionStart context but in skill format so it stays in the skill index.
> - **MCP `get_governance_context` tool**: same agent-role.yaml content exposed as an explicit tool call.

**SKILL autoContext** (`skills/ai-sdlc-governance/SKILL.md` line 4):
> autoContext: true

**Project-side fallback** (`.claude/settings.json`): re-wires the same scripts via `$CLAUDE_PROJECT_DIR` so the dogfood repo behaves identically without depending on the plugin being installed.

## Pattern Description

The framework injects governance context at **two distinct moments** with different levels of detail:

| Moment | Hook | Context | Detail level |
|--------|------|---------|--------------|
| Session start | `session-start.js` | Full governance: role, goal, blockedActions, blockedPaths, pre-commit checklist, NEVER trio, setup warnings | Verbose |
| Subagent spawn | `subagent-start.js` | Tighter: hard rules, blocked paths/actions, `permittedExternalPaths` advisory; drops pre-commit checklist | Minimal |

Both hooks read **the same source** (`.ai-sdlc/agent-role.yaml`) — the context differs only in which fields are surfaced. The subagent context is tighter because:
- Subagents don't drive the task lifecycle (the slash command body does)
- Subagents have shorter expected lifespans, so context bloat is a higher concern
- Subagent prompts already include task-specific context; the hook adds the governance layer only

The framework also injects context via **two non-hook channels**:
- **Skill autoContext**: `ai-sdlc-governance/SKILL.md` has `autoContext: true` so it loads automatically at session start. Provides duplicate-but-skill-formatted content that stays in the skill index for re-reference.
- **MCP `get_governance_context` tool**: on-demand pull surface (see `ai-sdlc--behavioral--just-in-time-context-via-mcp`)

The convergent design ensures **no agent loses context** regardless of how it was spawned (main session vs. subagent), how long the session has run (hook + JIT MCP refresh), or whether the plugin is installed (`.claude/settings.json` re-wires the same scripts).

## Underlying Theory

The framework's belief: **governance rules must reach the agent at the moment it could violate them.** Without per-spawn injection:

- Subagents spawned mid-session would inherit *user* context but not *governance* context (Claude Code's harness does not fire SessionStart for subagents — verified in `runAgent.ts:532-543`)
- A subagent that doesn't know about `blockedPaths` could attempt a write that the PreToolUse hook then denies; the agent would be confused
- Session-start-only context would degrade across long sessions as it gets summarised/truncated

The two-hook split reflects a **just-enough-context** discipline:
- Session start: the operator-facing context (pre-commit checklist, setup warnings) is relevant for the main session driving the lifecycle
- Subagent start: only the hard rules + blocked paths/actions — the subagent's job is narrower so the context is narrower

The autoContext skill + MCP tool provide **resilience under context pressure**: if a hook's injection gets truncated mid-session, the agent can re-read via the skill or the MCP tool.

## Mechanism

### Structure

```
SessionStart event:
  hooks/session-start.js fires:
    Read .ai-sdlc/agent-role.yaml
    Emit additionalContext with:
      - role + goal + constraints
      - blockedPaths + blockedActions
      - pre-commit checklist
      - NEVER trio (merge / close / force-push)
      - setup warnings (vitest-without-coverage, .env-with-spaces, …)
  hooks/check-plugin-version.js fires:
    Check installed plugin version vs main marketplace.json
    Emit staleness banner if stale (24h cache; honors AI_SDLC_DISABLE_VERSION_CHECK=1)

Skill autoContext fires:
  skills/ai-sdlc-governance/SKILL.md loads (autoContext: true)
  Adds the same governance rules but as a skill (stays in skill index)

SubagentStart event:
  hooks/subagent-start.js fires:
    Read .ai-sdlc/agent-role.yaml
    Emit additionalContext with:
      - 6 hard rules
      - blockedPaths + blockedActions
      - permittedExternalPaths advisory (cross-repo notes)
    [No pre-commit checklist, no setup warnings — subagent doesn't drive lifecycle]

On-demand pull:
  Subagent calls mcp__plugin_ai-sdlc_ai-sdlc__get_governance_context
    Returns full agent-role.yaml current state (post-edit fresh)
```

### Enforcement

- Both hooks are declared in `ai-sdlc-plugin/plugin.json` and re-wired via `.claude/settings.json` for plugin-uninstalled users
- The hook scripts have a `.test.mjs` colocated (`hooks/session-start.test.mjs`, `hooks/subagent-start.test.mjs`)
- The subagent-start.js script's existence is documented with a comment naming the upstream finding: "SessionStart hooks do NOT fire for subagents" (verified in claude-code source)
- The `.ai-sdlc/agent-role.yaml` source is in `blockedPaths` so the agent cannot tamper with what gets injected
- Project-side fallback (`.claude/hooks/{enforce-blocked-actions, collect-tool-sequence}.{js,sh}`) ensures non-plugin users get core governance even without the full plugin install

### Variations

- **Plugin-installed users**: full hook chain from plugin.json
- **Non-plugin users**: `.claude/settings.json` proxies the same scripts via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh`
- **Project copy**: `.claude/skills/ai-sdlc-governance/SKILL.md` is a project-side duplicate of the plugin skill (omits the cross-harness table — see CHANGELOG)
- **Plugin version check**: `check-plugin-version.js` is a *second* SessionStart hook in the richer plugin.json variant — staleness banner only, never blocks

## Cross-References

### Relies On Assumptions
- The Claude Code harness fires SessionStart at session start and SubagentStart at subagent spawn
- Subagent SessionStart does *not* fire (empirical, verified upstream)
- Context injection via hook is more reliable than via prompt text alone
- Verbose-then-tight is a sensible context discipline (driver vs. delegate)

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook is the structural enforcement of what the SessionStart/SubagentStart hooks declare
- `agent-role.yaml` is in `blockedPaths` so the injection source cannot be tampered with by the agent
- The skill autoContext provides a fallback channel if hook injection is missed

### Composes With Patterns
- `ai-sdlc--behavioral--just-in-time-context-via-mcp` (the on-demand pull channel)
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource` (the source files)
- `ai-sdlc--behavioral--prevent-blocked-actions-via-hook`
- `ai-sdlc--organizational--autocontext-skill-loading`

### Instances Across Frameworks
- **Claude Code** `claude-code--organizational--invisible-scaffolding.md` — 37 system-role reminders mid-session; AI-SDLC's pattern is more selective (two hook moments + JIT MCP pull)
- **PRD-Taskmaster** `prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md` — single CLAUDE.md injection; AI-SDLC has multiple channels
- **OpenSpec** uses CLI-driven context, not hook injection
- **Spec Kit** uses constitution-as-cascade; not per-spawn injection

### Theory Linkage
Serves **compliance-theory** (structure-based via hook injection): the rules reach the agent structurally, not just via prompt text. Also serves **externalization-theory** (prosthetic-cognition): governance state is in YAML, hooks pull from YAML, agents read what hooks inject — the cognition cascade is fully externalised.

## Economic Attributes
- **Cost Tier**: low (hook fires once per session and once per subagent spawn; YAML reads are cheap)
- **When to Skip**: never — the hooks are unconditional
- **Tradeoff**: gains per-spawn context refresh at the cost of context-window usage at session/subagent start
