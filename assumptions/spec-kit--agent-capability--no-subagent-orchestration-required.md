# Assumption: Single-Agent Sequential Execution Is Sufficient for the Entire Pipeline

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 4-11
- **Quote**:
> handoffs:
>   - label: Build Technical Plan
>     agent: speckit.plan
>     prompt: Create a plan for the spec. I am building with...
>   - label: Clarify Spec Requirements
>     agent: speckit.clarify
>     prompt: Clarify specification requirements
>     send: true

### Supporting Evidence
- **File**: templates/commands/plan.md, lines 4-8 — Handoffs to speckit.tasks and speckit.checklist — these are user-initiated transitions, not automated sub-agent dispatches.
- **File**: spec-driven.md, lines 77-103 — The SDD workflow describes sequential human-initiated steps: "/speckit.specify ... /speckit.plan ... /speckit.tasks ... /speckit.implement" — all executed as separate user commands.
- **File**: README.md, lines 121-153 — Get Started section shows strictly sequential user-invoked commands with no mention of autonomous orchestration.
- Absence: No command template references Task tools, subagent spawning, parallel agent dispatch, or orchestrator patterns. The word "subagent" does not appear anywhere in the framework.

## The Assumption

Spec Kit assumes that a single agent, operating in a single context session, can execute each pipeline stage sequentially when invoked by the user. There is no sub-agent orchestration, no parallel dispatch, no coordinator-worker pattern. Each slash command is a self-contained unit of work that completes within one agent session. Transitions between stages (specify to plan, plan to tasks, etc.) are handled via handoff metadata that suggests the next command but requires explicit user invocation.

## Why This Is an Assumption

Modern agent frameworks like Superpowers and Get-Shit-Done have discovered that complex tasks benefit from sub-agent orchestration — splitting work across isolated contexts with specialized roles. By not requiring sub-agent support, Spec Kit assumes that each pipeline stage is simple enough to complete within a single context window and agent session. An alternative framework might use a coordinator agent that automatically dispatches specification, planning, and implementation to specialized sub-agents with fresh contexts.

## Implications

This design choice maximizes compatibility (any agent with slash commands works) but potentially sacrifices quality for complex specifications. There is no mechanism for a "specification reviewer" agent to check the output of the "specification writer" — all quality checks happen within the same agent session. The handoff pattern between commands creates natural context reset points (user starts a new command = potentially fresh context), which partially compensates for context degradation. However, it places the orchestration burden on the user.

## Dependencies and Conflicts

### Depends On
- Each pipeline stage fits within a single agent context window
- Users will reliably invoke the next command in the pipeline
- Quality can be achieved without multi-agent review

### Conflicts With
- superpowers' subagent-spawning-as-primitive assumption (which requires multi-agent coordination)
- get-shit-done's fresh-context-per-agent model (which automates context management)
- Multi-agent quality review patterns (implementer + reviewer + code quality reviewer)

### Related Patterns
- User-as-orchestrator pattern (human manages stage transitions)
- Handoff metadata pattern (commands suggest but don't enforce next steps)
- Natural context reset via command boundaries

### Related Interceptions
- Handoff metadata in command frontmatter provides suggested next commands
- Extension hooks (before/after each command) allow injecting additional steps
