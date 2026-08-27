# Pattern: Quality Degradation Awareness

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: self-monitoring
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 103-111
- **Quote**:
> ## Quality Degradation Curve
>
> | Context Usage | Quality | Claude's State |
> |---------------|---------|----------------|
> | 0-30% | PEAK | Thorough, comprehensive |
> | 30-50% | GOOD | Confident, solid work |
> | 50-70% | DEGRADING | Efficiency mode begins |
> | 70%+ | POOR | Rushed, minimal |
>
> **Rule:** Plans should complete within ~50% context. More plans, smaller scope, consistent quality. Each plan: 2-3 tasks max.

### Additional Occurrences
- **docs/ARCHITECTURE.md** (lines 477-479): Context monitor thresholds -- WARNING at 35% remaining, CRITICAL at 25% remaining.
- **hooks/gsd-context-monitor.js**: Runtime hook that injects warnings into agent context at threshold crossings.
- **get-shit-done/references/tdd.md** (lines 250-264): "TDD plans target ~40% context usage (lower than standard plans' ~50%)" with explicit rationale for the lower budget.
- **agents/gsd-planner.md** (lines 350-398): Scope estimation rules with per-task context estimates and split signals.

## Pattern Description

Quality degradation awareness is a self-monitoring pattern where the framework explicitly models how LLM output quality degrades as context windows fill. It encodes this model into planning constraints (2-3 tasks per plan, ~50% target context usage), runtime monitoring (context monitor hook with 35%/25% warnings), and task sizing rules. The framework treats context exhaustion not as a hard failure but as a gradual quality loss -- the LLM doesn't crash, it gets sloppy, producing rushed and minimal work. The response is architectural: prefer many small plans with fresh context windows over fewer large plans that degrade.

## Underlying Theory

LLMs exhibit measurable quality degradation as their context windows fill. The theory is that this degradation is smooth and predictable: peak quality at low utilization, good quality through 50%, then noticeable degradation begins, becoming poor beyond 70%. This is not a technical limitation (tokens run out) but a behavioral one (the model begins to cut corners, skip verification, produce minimal implementations). By modeling this curve explicitly, the framework can make structural decisions that keep agents operating in their quality sweet spot.

## Mechanism

### Structure
1. **Planning constraint**: Plans limited to 2-3 tasks, targeting ~50% context usage
2. **Task sizing**: Tasks estimated at 10-40% context each based on file count and complexity
3. **Split signals**: Mandatory split when tasks > 3, files > 15, or multiple subsystems in one plan
4. **TDD adjustment**: TDD plans budget ~40% due to RED-GREEN-REFACTOR cycle overhead
5. **Runtime monitoring**: Context monitor hook tracks usage and injects warnings at 35% and 25% remaining
6. **Fresh context per agent**: Each spawned agent gets a clean 200K context window

### Enforcement
- **Plan checker** (Dimension 5: Scope Sanity): Rejects plans with 5+ tasks or 15+ files as blockers
- **Context monitor hook**: Injects "Avoid starting new complex work" warning at 35% remaining, escalates to CRITICAL at 25%
- **Architectural principle**: "Fresh Context Per Agent" -- every subagent spawned gets a clean context window, eliminating accumulated context rot
- **Debounce**: Context warnings debounce at 5 tool uses between repeats, with severity escalation bypassing debounce

### Variations
- **Standard plans**: Target ~50% context usage with 2-3 tasks
- **TDD plans**: Target ~40% context usage (lower due to RED-GREEN-REFACTOR cycle overhead)
- **Complex tasks**: Single complex task can consume ~30-40% context alone
- **Simple tasks**: Three simple tasks at ~10-15% each stay within budget

## Cross-References

### Relies On Assumptions
- LLM quality degrades smoothly with context utilization
- This degradation is behavioral (corner-cutting) not technical (token exhaustion)
- Fresh context windows restore peak quality
- Quality degradation is predictable enough to plan around

### Protected By Interceptions
- Context monitor hook provides runtime enforcement
- Plan checker scope sanity dimension catches oversized plans
- "Analysis paralysis guard" (executor) catches stuck agents consuming context without producing output

### Composes With Patterns
- Thin orchestrator pattern (orchestrators use ~15% context, leaving room for agents)
- Wave-based parallel execution (each executor gets fresh context)
- Plan-check-replan loop (scope sanity checked before execution)

### Instances Across Frameworks
- No direct analog in the Superpowers framework. Superpowers uses phase-based decomposition but does not explicitly model or monitor context degradation curves.
