# Pattern: Just-in-Time Context via MCP Tools

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/mcp-server/src/tools/get-governance-context.ts (declared in framework report)
- **Lines**: tool declaration in `ai-sdlc-plugin/plugin.json`
- **Quote** (from framework report `ai-sdlc.md` lines 286-298):
> | `get_governance_context` | `get-governance-context.ts` | Returns current `.ai-sdlc/agent-role.yaml` constraints + governance config (the same YAML the hooks read; available to subagents that can't run hooks). |
> | `get_review_policy` | `get-review-policy.ts` | Returns `.ai-sdlc/review-policy.md` content for review agents (used by `refinement-reviewer` + `rebase-resolver`). |

### Additional Occurrences

**Refinement-reviewer tool grant** (`agents/refinement-reviewer.md` line 9):
> tools: … - mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy

**Rebase-resolver tool grant** (`agents/rebase-resolver.md` line 10):
> tools: … - mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy

**Framework report on context architecture** (`ai-sdlc.md` lines 351-359):
> - **SessionStart** (`hooks/session-start.js`): parses `.ai-sdlc/agent-role.yaml`, emits structured `additionalContext`…
> - **SubagentStart** (`hooks/subagent-start.js`): tighter context — drops the pre-commit checklist (subagents don't drive lifecycle) but keeps the six hard rules and `permittedExternalPaths` advisory. Explicit comment: "SessionStart hooks do NOT fire for subagents"
> - **Skill autoContext** (`ai-sdlc-governance/SKILL.md`): `autoContext: true` triggers automatic load at session start
> - **MCP `get_governance_context` tool**: same agent-role.yaml content exposed as an explicit tool call (useful for subagents that the hook context already injected, but want to re-fetch; also a clean injection point if the hook context was truncated).
> - **MCP `get_review_policy` tool**: lets reviewer subagents pull `.ai-sdlc/review-policy.md` on demand instead of relying on hook-injected context.

## Pattern Description

The framework provides governance context through **four convergent channels** with different freshness/scope tradeoffs:

| Channel | Mechanism | When loaded |
|---------|-----------|-------------|
| **SessionStart hook** | `additionalContext` injected at session start | Once per Claude Code session |
| **SubagentStart hook** | Tighter context injected at subagent spawn | Once per subagent dispatch |
| **autoContext skill** | `autoContext: true` in `SKILL.md` frontmatter | Auto-loaded at session start |
| **MCP tool** | `get_governance_context` / `get_review_policy` callable from agent | On-demand, fresh from disk |

The MCP tool channel is the JIT (just-in-time) surface: an agent that needs fresh governance context (because the session is long, because the hook context was truncated, because the file on disk has been updated mid-session) can call the MCP tool and get the latest YAML or markdown directly, without relying on hook-injected memory.

Reviewer subagents explicitly grant `mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy` so they can pull `.ai-sdlc/review-policy.md` at the moment of judgment rather than relying on the prompt's static copy.

## Underlying Theory

The framework's belief: **context-window injection at session start is necessary but not sufficient.** Three failure modes the JIT channel addresses:

1. **Truncation**: long sessions can push session-start context out of attention. JIT fetch restores it.
2. **Staleness**: governance YAML and review policy are edited continuously; hook-injected context reflects session start state, not current state. JIT fetch ensures the agent reasons against the latest rules.
3. **Subagent isolation**: subagents are separate context windows. SubagentStart hooks inject a tighter context but cannot match the richness of in-session context. JIT MCP tools give subagents an explicit pull channel.

The pattern reflects the framework's **prosthetic-cognition** theory: governance state is externalised to YAML/markdown files, and agents pull from those files on demand rather than memorising them. The MCP tool surface is the pull channel; the hooks are the push channel; both compose.

The pattern also gives the framework a **single source of truth** — `.ai-sdlc/agent-role.yaml` is the file the hooks read, the file the MCP tool returns, and the file the agent is told it cannot edit. The agent's behavioural compliance and the framework's enforcement are reading from the same artifact.

## Mechanism

### Structure

```
Session start:
  hooks/session-start.js reads agent-role.yaml + emits additionalContext
  skills/ai-sdlc-governance/SKILL.md auto-loads (autoContext: true)

Subagent dispatch:
  hooks/subagent-start.js injects tighter governance context
  Subagent prompt + injected context arrive in subagent session

During subagent run (JIT):
  Subagent calls mcp__plugin_ai-sdlc_ai-sdlc__get_governance_context
    → MCP server reads agent-role.yaml from disk
    → Returns current YAML to subagent as tool result

  Subagent calls mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy
    → MCP server reads .ai-sdlc/review-policy.md from disk
    → Returns current markdown to subagent as tool result
```

### Enforcement

- MCP tools are declared in `ai-sdlc-plugin/plugin.json` and exposed via `mcp__plugin_ai-sdlc_ai-sdlc__<tool>` namespace
- The reviewer and rebase-resolver agents include the relevant MCP tools in their `tools:` grants
- The MCP server uses a path resolution order (`AI_SDLC_PROJECT_ROOT` → `CLAUDE_PROJECT_DIR` → cwd-walk for `backlog/`) so it always reads from the correct project, even under Pattern C routing
- The agent-role.yaml file is in `.ai-sdlc/` which is blocked from agent writes — agents can read via MCP but cannot tamper

### Variations

- **Read-only governance** (`get_governance_context`): for any subagent that needs to know blocked actions or permitted external paths
- **Read-only policy** (`get_review_policy`): for reviewer subagents to pull calibration text JIT
- **Telemetry consumption** (`list_detected_patterns`): for the `/detect-patterns` flow to read the tool-sequence corpus
- **Pipeline step wrappers** (`pipeline_step_<N>_<name>` ×14): expose RFC-0012 Phase 3 step functions as MCP tools

## Cross-References

### Relies On Assumptions
- Hook-injected context can become stale or be truncated
- MCP tool calls are cheap relative to LLM context window pressure
- A single source of truth (the YAML file) shared between hooks and MCP tools eliminates drift
- Subagents are isolated context windows that benefit from pull-based context refresh

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook prevents writes to `.ai-sdlc/**` so MCP-returned content cannot be mutated by the agent
- The MCP server's path resolution prevents reads from the wrong project root
- The MCP server is a separate process from the agent, so the agent cannot corrupt it

### Composes With Patterns
- `ai-sdlc--organizational--session-start-context-injection`
- `ai-sdlc--organizational--subagent-start-context-injection`
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource`
- `ai-sdlc--cognitive--cli-does-math-llm-presents` (both rely on externalised state)

### Instances Across Frameworks
- **Claude Code** `claude-code--organizational--invisible-scaffolding.md` — context-injection at every turn; AI-SDLC's pattern uses MCP for explicit JIT pull
- **PRD-Taskmaster** `prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md` — push-based context only
- **OpenSpec** has CLI-JSON contracts (analogous to MCP tools for governance state)
- **Spec Kit** uses similar tool-based context fetching

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end): governance state is externalised to YAML/markdown, and agents pull from those files on demand. Also serves **error-theory** (architectural): the JIT pull addresses context truncation and staleness as architectural facts of long-running sessions.

## Economic Attributes
- **Cost Tier**: low (single MCP tool call per pull; no LLM tokens for the call itself, only for processing the result)
- **When to Skip**: when the session is short and hook-injected context is recent enough — MCP pull is redundant
- **Tradeoff**: gains context freshness + subagent context refresh at the cost of MCP server infrastructure
