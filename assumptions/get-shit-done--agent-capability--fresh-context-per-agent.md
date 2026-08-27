# Assumption: Fresh Context Windows Prevent Quality Degradation

## Metadata
- **Framework**: get-shit-done
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 70-74
- **Quote**:
> Every agent spawned by an orchestrator gets a clean context window (up to 200K tokens). This eliminates context rot -- the quality degradation that happens as an AI fills its context window with accumulated conversation.

### Supporting Evidence
- **File**: docs/ARCHITECTURE.md, lines 240-255 — Wave execution model confirms "Each executor gets: Fresh 200K context window"
- **File**: README.md, line 9 — "Solves context rot -- the quality degradation that happens as Claude fills its context window."
- **File**: agents/gsd-planner.md, lines 100-110 — Quality Degradation Curve showing peak quality at 0-30% context, poor quality at 70%+
- **File**: get-shit-done/references/tdd.md, lines 241-264 — TDD plans target ~40% context usage due to heavier back-and-forth

## The Assumption

GSD assumes that spawning a new agent with a fresh context window is sufficient to eliminate quality degradation. It treats "context rot" as the primary cause of unreliable AI coding output, and fresh contexts as the primary solution. This positions context window management as the central engineering problem in agentic development, rather than (for example) model capability limits, task decomposition quality, or specification ambiguity.

## Why This Is an Assumption

Context rot is real but the assumption that fresh contexts fully solve it is stronger than the evidence warrants. Quality degradation could also stem from: (1) poor task decomposition regardless of context freshness, (2) the new agent lacking conversational history that built shared understanding, (3) the overhead of reconstructing context from files rather than conversation memory. A framework making the opposite assumption might invest in better context compression or prioritization within a single long-running session rather than spawning new agents.

## Implications

This assumption drives GSD's entire multi-agent architecture. Every workflow spawns specialized agents with fresh windows rather than letting a single agent work through an extended session. It leads to the plan-as-prompt pattern (PLAN.md must contain everything the executor needs), the elaborate state management system (STATE.md, SUMMARY.md), and the strict 2-3 tasks per plan sizing. It also imposes the cost of context reconstruction: each new agent must read project files, plans, and state before it can begin work.

## Dependencies and Conflicts

### Depends On
- Agent runtime supports spawning subagents with independent context windows (Task/SubAgent primitives)
- File-based state is sufficient to reconstruct working context for a new agent

### Conflicts With
- Approaches that value accumulated conversational context (e.g., pair-programming style continuous sessions)
- Systems that invest in context compression rather than context replacement

### Related Patterns
- Thin orchestrator pattern (orchestrators never do heavy lifting, they spawn agents)
- Plan-as-prompt pattern (PLAN.md is the prompt)
- Wave-based parallel execution (each wave gets fresh agents)

### Related Interceptions
- Context monitor hook (gsd-context-monitor.js) warns when context is running low
- Analysis paralysis guard (5+ reads without action triggers intervention)
