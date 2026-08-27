# Assumption: Plugin Subagents Cannot Use the Agent Tool (One-Level-Deep Limit)

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/commands/execute.md`
- **Lines**: 21-27
- **Quote**:
> ## Why this lives in the slash command body (not a subagent)
>
> The Step 0-13 pipeline used to live here, then briefly moved to an `execute-orchestrator` subagent (AISDLC-82) for a cleaner parallel-runs design, then moved back here (AISDLC-98) once it became clear the harness blocks the orchestrator pattern. Rationale:
>
> - **Plugin subagents cannot use the `Agent` tool.** Empirical proof: the parallel-execution test for AISDLC-69.2 returned `"No such tool available: Agent. Agent is not available inside subagents."` regardless of frontmatter declarations. Claude Code filters `Agent` out of every plugin subagent's tool grant one level deep — the allowlist form `Agent(developer, ...)` is silently dropped just the same.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md`, "Parallel runs" section
> Plugin subagents cannot use the `Agent` tool (Claude Code filters it one level deep — verified via AISDLC-69.2 test). The pipeline therefore lives inline in the slash command body, not in a subagent middleman (AISDLC-82 reverted by AISDLC-98).

- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`, Lines 258-261
> You do NOT have the `Agent` tool. Plugin subagents cannot spawn other subagents (the harness blocks it one level deep regardless of frontmatter declarations — empirical proof in AISDLC-69.2 / AISDLC-98). If you need help, escalate via the return JSON.

- Identical reminder in `refinement-reviewer.md` lines 243-245.

## The Assumption

The framework takes for granted — based on empirical platform behaviour, not policy — that the Claude Code harness will refuse to grant the `Agent` tool to any subagent spawned by another agent. This is treated as a hard, immovable platform constraint that the framework's architecture must accommodate, not negotiate. As a consequence, the entire Step 0-15 pipeline lives in a slash-command body running in the main Claude Code session, rather than in an "orchestrator" subagent that could be cleanly composed.

## Why This Is an Assumption

This is an `implicit-absence` made explicit through painful experience: a more elegant architecture (an orchestrator subagent that spawns the developer + three reviewers) was tried in AISDLC-82 and reverted in AISDLC-98 once the platform was empirically proven to filter `Agent` out of subagent tool grants. The framework could have instead (a) gone upstream and lobbied Claude Code to permit nested Agent calls, (b) used non-Agent IPC (file-based dispatch, MCP tools that mimic subagent calls), or (c) accepted the platform behaviour but worked around it differently. AI-SDLC chose the third — hoist the orchestrator into the slash-command body — and codified that as the canonical pattern. It is an assumption because nothing in the spec rules out platforms where nested Agent works; the architecture is bound to a specific Claude Code version's tool-filtering behaviour.

## Implications

- The entire `execute.md` (~1100 lines) lives inline rather than in a subagent because the slash-command body runs in the main Claude Code session where `Agent` IS available.
- `orchestrator-tick.md` is structured identically — also in a slash-command body, also for the same reason ("Why this lives in the slash command body (not a subagent)" — verbatim cross-reference to CLAUDE.md).
- Subagent prompts must explicitly disclaim Agent-tool availability and tell the subagent to "escalate via the return JSON" if it needs help.
- The `disallowedTools: [AgentTool]` declaration in every agent frontmatter is defensive belt-and-braces, not actually load-bearing — the platform filter already blocks it.
- Parallelism is achieved per-Claude-Code-session (run `/loop /ai-sdlc execute <task-id>`), not per-subagent.

## Dependencies and Conflicts

### Depends On
- The Claude Code platform's specific tool-filtering implementation (verified at AISDLC-69.2 test time).
- The slash-command-body execution context having full main-session tool access.

### Conflicts With
- `bmad--agent-capability--subagent-spawning-as-primitive` — BMAD assumes the subagent-spawning primitive composes naturally and recursively.
- The Spec-Kit assumption that agent-agnostic uniform capability extends across spawning depth.

### Related Patterns
- Slash-command-body-as-orchestrator pattern (the canonical AI-SDLC orchestration site).
- `Agent(developer, code-reviewer, ...)` allowlist declaration at the slash-command frontmatter level.

### Related Interceptions
- `rebase-resolver.md` and `refinement-reviewer.md` carry the verbatim "You do NOT have the `Agent` tool" reminder as an attention-director, since the absent capability is the kind of thing a hopeful LLM might try anyway.

### Theory Linkage
Linked to the **externalization theory**: the framework treats the platform's capability boundary as immovable and externalises its orchestration logic into a slash-command artifact that lives at the boundary. Also linked to the **error theory**: the framework predicts the LLM will "hopefully" try `Agent` from inside a subagent — and pre-empts the wasted-turn with a verbatim disclaimer.
