# Assumption: Subagent Spawning Is a Reliable Primitive Operation

## Metadata
- **Framework**: superpowers
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 9-11
- **Quote**:
> **Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need.

### Supporting Evidence
- **File**: skills/subagent-driven-development/SKILL.md, lines 87-101 — Model selection assumes the ability to choose model tier per subagent: "Use the least powerful model that can handle each role to conserve cost and increase speed. **Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): use a fast, cheap model."
- **File**: skills/executing-plans/SKILL.md, lines 12-14 — Explicitly states subagent support is the preferred path: "Tell your human partner that Superpowers works much better with access to subagents. The quality of its work will be significantly higher if run on a platform with subagent support (such as Claude Code or Codex)."
- **File**: skills/dispatching-parallel-agents/SKILL.md, lines 68-74 — Uses Task tool as a concurrent dispatch primitive: "Task('Fix agent-tool-abort.test.ts failures') / Task('Fix batch-completion-behavior.test.ts failures') / Task('Fix tool-approval-race-conditions.test.ts failures') // All three run concurrently"
- **File**: skills/subagent-driven-development/SKILL.md, lines 102-118 — Four-status protocol (DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED) assumes structured communication with subagents.
- **File**: skills/subagent-driven-development/implementer-prompt.md, lines 57-72 — Escalation instructions assume subagent can communicate back to controller: "Report back with status BLOCKED or NEEDS_CONTEXT. Describe specifically what you're stuck on, what you've tried, and what kind of help you need. The controller can provide more context, re-dispatch with a more capable model, or break the task into smaller pieces."

## The Assumption

The framework assumes that the agent operates in an environment where spawning isolated subagents is a reliable, repeatable primitive. Subagents are expected to: (1) execute in isolated contexts without inheriting parent session state, (2) be dispatchable with specific model tier selections (cheap/standard/capable), (3) support structured bidirectional communication (questions from subagent, answers from controller), (4) run concurrently for parallel workloads, and (5) be individually addressable for re-dispatch with modified parameters. The entire SDD workflow — the framework's recommended execution mode — is architecturally dependent on this primitive.

## Why This Is an Assumption

Subagent spawning is a platform-specific capability, not a universal LLM feature. Most LLM deployments (API calls, chat interfaces, basic integrations) have no concept of subagent spawning. Even within supported platforms, the capabilities vary: Claude Code supports Task tool dispatch, but model tier selection and concurrent execution may behave differently than assumed. A framework that made the opposite assumption would design for single-session, sequential execution as the primary path, treating subagent dispatch as an optional optimization rather than a structural requirement.

## Implications

This assumption shapes the entire execution architecture. The framework's quality model depends on three distinct subagent roles per task (implementer + spec reviewer + code quality reviewer), which means a single task generates 3+ subagent invocations. The parallel dispatch skill further multiplies this. The executing-plans skill exists essentially as a degraded fallback for environments lacking subagent support. The model selection guidance creates an implicit three-tier cost model that only makes sense if the platform exposes model choice per subagent. Without subagent support, the framework loses its primary quality mechanism (two-stage review) and must fall back to self-review within a single context.

## Dependencies and Conflicts

### Depends On
- Platform provides Task/subagent tool (Claude Code, Codex)
- Platform supports concurrent subagent execution (for parallel dispatch)
- Subagent isolation actually works (no context leakage)

### Conflicts With
- Frameworks designed for single-context execution
- Environments where each LLM call is stateless and independent
- Cost-constrained deployments where 3+ subagent calls per task is prohibitive

### Related Patterns
- Fan-out-fan-in (parallel dispatch with aggregation)
- Review-gate (two-stage review after each task)
- Pipeline (sequential task execution with checkpoints)

### Related Interceptions
- "Never dispatch multiple implementation subagents in parallel" (SDD red flag) — protects against file conflicts
- "Don't try to fix manually (context pollution)" — enforces subagent isolation boundary
