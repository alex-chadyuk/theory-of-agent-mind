# Interception: MCP `get_governance_context` On-Demand Fallback

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Context loss after hook injection — long session truncates the initial SessionStart context, subagent didn't get full context, or context was overwritten by intermediate tool outputs; agent needs a way to re-fetch governance on demand
- **Delivery Mechanism**: MCP server tool `get_governance_context` returning the current `agent-role.yaml` content
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/mcp-server/src/tools/get-governance-context.ts
- **Quote** (per framework report):
> Returns current `.ai-sdlc/agent-role.yaml` constraints + governance config (the same YAML the hooks read; available to subagents that can't run hooks).

- **File**: knowledge-base/frameworks/ai-sdlc.md "Context Management"
- **Lines**: 356
- **Quote**:
> **MCP `get_governance_context` tool**: same agent-role.yaml content exposed as an explicit tool call (useful for subagents that the hook context already injected, but want to re-fetch; also a clean injection point if the hook context was truncated).

## The Interception

### Trigger
The agent invokes `mcp__plugin_ai-sdlc_ai-sdlc__get_governance_context`. Triggers can be:
- Agent self-initiating after detecting context staleness.
- A prompt instructing the agent to "consult get_governance_context before X."
- Reviewer subagents fetching review policy.

### Redirect
The tool returns the current YAML content. Agent re-loads the rules. The MCP path is independent of the hook path — even if the hook didn't fire (e.g., across-harness call via Codex bridge), this tool reaches the same data.

### Mechanism
MCP server (`ai-sdlc-plugin/mcp-server/src/tools/get-governance-context.ts`) wraps a file read of `.ai-sdlc/agent-role.yaml`. The MCP protocol is stateless and accessible from any agent that has the MCP server registered (which is the default for the plugin).

## Failure Mode Analysis

### What Goes Wrong Without This
Long-running session, the initial SessionStart context has been truncated by intervening tool outputs. Agent forgets it can't `gh pr merge`. Tries, gets denied, looks confused. No way to re-orient without re-starting the session.

Subagent variant: Codex-bridge reviewer runs in Codex's sandbox where Claude Code hooks don't fire. The MCP path is its only way to access governance.

### How Common Is This Failure
The framework added this tool specifically because of subagent context coverage gaps and long-session context dilution. The presence of the dedicated MCP tool suggests anticipated need.

### Model Specificity
Affects models with smaller context windows more (faster dilution). The MCP path is model-agnostic.

## Layering

### Layer Depth
First-order attention-director with on-demand semantics. Layered with:
- SessionStart hook (proactive injection)
- SubagentStart hook (proactive injection at spawn)
- SKILL `autoContext: true` (proactive)

The MCP tool is the *reactive* path; the hooks are the *proactive* paths.

### Related Interceptions
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — proactive sibling
- `ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt` — proactive subagent sibling
- `ai-sdlc--attention-director--get-review-policy-mcp-tool` — analogous tool for review policy

### Guards Pattern
Guards the governance-availability invariant — agents must always have a way to access the rules, regardless of which surface failed.

### Based On Assumption
Hook injection can fail or get diluted; an on-demand tool path is a reliable fallback. MCP is the platform-neutral channel (works across Claude Code, Codex, generic LLM runners).

## Effectiveness

### Evidence of Effectiveness
- Distinct tool from `get_review_policy` (separate concern, separate cache).
- MCP server is registered in `plugin.json` and `.claude-plugin/plugin.json`.
- Cross-harness availability.

### Potential Weaknesses
- Requires the agent to invoke proactively; not automatic.
- The tool returns raw YAML; the agent must parse and apply.
- Latency higher than in-context (MCP roundtrip).

### Comparable Approaches
OpenSpec's `openspec status --json` and `openspec instructions --json` are similar on-demand contract-fetch tools. AI-SDLC's distinction is the *governance*-specific scope and the MCP delivery channel.

## Theory Linkage

Supports **externalization-theory** in the prosthetic-cognition direction: governance is externalised and accessible on demand, not memorised. Supports **compliance-theory** structure-based: the tool exists as an architectural surface, not a verbal "consult the YAML" instruction.
