# Assumption: Subagent Spawning Is a Host-Platform Capability OpenSpec Can Borrow

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/archive-change.ts
- **Lines**: 67
- **Quote**:
> If user chooses sync, use Task tool (subagent_type: "general-purpose", prompt: "Use Skill tool to invoke openspec-sync-specs for change '<name>'. Delta spec analysis: <include the analyzed delta spec summary>"). Proceed to archive regardless of choice.

### Supporting Evidence
- **File**: src/core/templates/workflows/archive-change.ts, lines 182 — the same Task-tool delegation appears in the slash-command body, verbatim.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 124 and 371 — the bulk path takes a slightly different route ("Use the openspec-sync-specs approach (agent-driven intelligent merge)") which is documented as a Skill-tool invocation rather than a Task-tool spawn, demonstrating that the framework intentionally varies its subagent strategy based on the host capability.
- **File**: src/core/templates/workflows/explore.ts, lines 13-15, 282 — explore explicitly bans implementation; this is the only workflow where subagent escalation is specifically forbidden ("you must NEVER write code or implement features").
- **File**: Phase 1 framework report — "OpenSpec is single-agent with intra-skill subagent escape hatches, not a multi-agent orchestration framework. ... `opsx:archive` calls `Task` to invoke `openspec-sync-specs`. ... This is the only documented multi-agent handoff in the prompt set."
- **File**: src/core/templates/workflows/feedback.ts, lines 47-50 — feedback uses a different escalation pattern (shell-out to `openspec feedback` CLI), not subagent.

## The Assumption

OpenSpec assumes its host platform exposes a `Task`-shaped subagent primitive (Claude Code's `Task` tool with `subagent_type: "general-purpose"`) that can be invoked from inside a skill body, and that invoking a fresh subagent will reliably restart the `openspec-sync-specs` skill with a clean context. The framework explicitly hard-codes this in the only multi-agent handoff that exists (archive → sync). For tools that lack `Task`, the framework provides a fallback ("Use the Skill tool to invoke `openspec-sync-specs`") but does not provide a CLI-side merge or any other no-subagent path.

## Why This Is an Assumption

The assumption is two-layered: (1) **Subagent availability** — a host-tool capability the framework does not detect or feature-flag; the prompt unconditionally tells the agent to use `Task`. (2) **Subagent reliability** — that the spawned subagent will faithfully invoke the named skill, parse its instructions, and not hallucinate a sync result. A framework that disbelieved either layer would either implement the merge in deterministic CLI code (Phase 3 of `openspec-parallel-merge-plan.md`) or run sync inline in the same agent context.

## Implications

OpenSpec gets a "fresh context" for the merge step (Claude Code's Task spawns a clean subagent) at the cost of platform lock-in: tools without a Task-equivalent must fall back to the Skill-tool path which keeps the dirty context. This contrasts sharply with frameworks like BMAD that build their own subagent orchestration. The choice limits OpenSpec's multi-agent topology to exactly one handoff edge (archive→sync), making OpenSpec firmly single-agent except at that seam. It also explains why explore's "you must NEVER write code" interception is needed: without subagent isolation, an explore agent that gets derailed into implementation would corrupt the change directly, with no clean-context-recovery layer behind it.

## Dependencies and Conflicts

### Depends On
- The host platform exposes a Task-shaped subagent tool with the documented `subagent_type: "general-purpose"` parameter (Claude Code in particular).
- Subagents inherit the same OpenSpec skill installations and CLI access.
- The user has installed both the archive AND sync skills (the `core` profile does include both, by design).

### Conflicts With
- spec-kit's "no subagent escalation" model (planning and implementation share one agent context).
- BMAD's first-class multi-agent orchestration with named personas — OpenSpec deliberately doesn't go that far.
- Tools listed as "skills only" in `src/core/command-generation/adapters/*` (Forge, Kimi, Trae) where slash-command-style Task invocation is unavailable.

### Related Patterns
- Subagent-as-clean-context handoff
- One-edge multi-agent topology
- Host-platform-capability borrowing (OpenSpec doesn't define its own subagent runtime)

### Related Interceptions
- The explore-stance "no implementation" guard (explore.ts:282) functions as a substitute for subagent isolation in workflows where Task-style handoff is not available.
- "Use Task tool (subagent_type: 'general-purpose', prompt: 'Use Skill tool to invoke openspec-sync-specs ...')" is itself an interception against agents that would otherwise inline the merge into the archive flow.

### Theory Linkage
- Reinforces a Compliance Theory positioned toward `structure-based`: the merge is structurally re-rooted in a fresh agent rather than persuaded into correctness.
- Supports an Externalization Theory toward `prosthetic-cognition` for the sync step (the new agent re-reads the artifacts from disk).
