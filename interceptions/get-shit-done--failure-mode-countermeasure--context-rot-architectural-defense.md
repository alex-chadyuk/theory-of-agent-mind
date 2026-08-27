# Interception: Context Rot Architectural Defense

## Metadata
- **Framework**: get-shit-done
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Quality degradation as context window fills
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: docs/ARCHITECTURE.md
- **Lines**: 70-74
- **Quote**:
> Fresh Context Per Agent: Every agent spawned by an orchestrator gets a clean context window (up to 200K tokens). This eliminates context rot — the quality degradation that happens as an AI fills its context window with accumulated conversation.

### Supporting Evidence
- **File**: README.md — "Solves context rot — the quality degradation that happens as Claude fills its context window."
- **File**: commands/gsd/execute-phase.md — "Context budget: ~15% orchestrator, 100% fresh per subagent."
- **File**: hooks/gsd-context-monitor.js — Runtime warning injection at 35%/25% remaining context.

## The Interception

### Trigger
Always-on. This is an architectural-level defense, not a runtime detection. The entire multi-agent architecture is designed to prevent context rot from occurring.

### Redirect
Rather than detecting context rot and recovering, GSD prevents it structurally:
1. Orchestrators stay at 10-15% context utilization
2. Each specialized agent gets a fresh 200k context window
3. Agents communicate through files (not conversation)
4. Context monitor hook warns when approaching limits
5. Pause/resume system enables clean session handoff

### Mechanism
Structural constraint — the fresh-context-per-agent architecture makes context rot impossible for individual agents (they start fresh). The context monitor hook provides runtime detection for the remaining risk (orchestrator or long-running agents approaching limits). File-based state persistence ensures information isn't lost when contexts are replaced.

## Failure Mode Analysis

### What Goes Wrong Without This
In a single-context architecture, the agent processes questioning, research, requirements, roadmap, planning, and execution all within one session. By execution time, the context is 70%+ full of prior conversation, and output quality degrades — the planner's instructions are far back in context, details are forgotten, and the agent produces rushed or incomplete work. This is the "context rot" that GSD's entire architecture is designed to prevent.

### How Common Is This Failure
Universal. All current LLMs degrade with full contexts. This is GSD's central design motivation — the entire framework exists to solve this problem. The README leads with it.

### Model Specificity
Applies to all LLMs with finite context windows. Future models with larger or more robust context handling may reduce the severity, but the architectural defense remains beneficial.

## Layering

### Layer Depth
Deepest architectural-level countermeasure. The hook-based context monitor is a secondary runtime defense within this architectural framework.

### Related Interceptions
- Context depletion warning (runtime detection within the architectural defense)
- Analysis paralysis guard (prevents unnecessary context consumption)
- Thin orchestrator budget (~15% guideline for orchestrators)

### Guards Pattern
- Thin orchestrator delegation (the organizational structure implementing this defense)
- Wave-based parallel execution (each parallel agent gets fresh context)
- Mandatory initial read (the cost of fresh context — agents must reconstruct from files)

### Based On Assumption
- Context rot is the primary cause of agent quality degradation
- Fresh context per agent effectively prevents context rot
- The overhead of context reconstruction (file reads) is worth the quality benefit

## Effectiveness

### Evidence of Effectiveness
The fact that GSD's entire architecture is built around this defense — not retrofitted — demonstrates conviction. The multi-layered approach (architecture + hook + guidelines) provides defense in depth. The context monitor's empirical thresholds (35%/25%) and debounce logic suggest real-world tuning.

### Potential Weaknesses
1. Context reconstruction cost — each fresh agent must read multiple files, consuming 15-30% of its context on setup
2. Loss of conversational context — nuance from conversation doesn't transfer through files
3. File-based state may miss implicit understandings built up during conversation
4. The orchestrator itself can still experience context rot in complex, multi-phase workflows

### Comparable Approaches
- Superpowers uses subagent spawning with fresh context (similar architectural principle) but doesn't have runtime context monitoring hooks.
- Aider uses "map" summaries to manage context — compression within a single session rather than fresh contexts.
