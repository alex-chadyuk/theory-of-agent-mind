# Assumption: LLM Output Quality Degrades Predictably with Context Usage

## Metadata
- **Framework**: get-shit-done
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 100-110
- **Quote**:
> ## Quality Degradation Curve
>
> | Context Usage | Quality | Claude's State |
> |---------------|---------|----------------|
> | 0-30% | PEAK | Thorough, comprehensive |
> | 30-50% | GOOD | Confident, solid work |
> | 50-70% | DEGRADING | Efficiency mode begins |
> | 70%+ | POOR | Rushed, minimal |

### Supporting Evidence
- **File**: hooks/gsd-context-monitor.js, lines 27-28 — WARNING at 35% remaining (65% used), CRITICAL at 25% remaining (75% used)
- **File**: get-shit-done/references/tdd.md, lines 241-264 — TDD plans target ~40% context, lower than standard ~50%, because "The back-and-forth is inherently heavier"
- **File**: agents/gsd-planner.md, lines 354-355 — "Plans should complete within ~50% context (not 80%). No context anxiety, quality maintained start to finish"
- **File**: agents/gsd-plan-checker.md, lines 219-228 — Scope sanity thresholds: target ~50% context, warning ~70%, blocker 80%+

## The Assumption

GSD assumes that LLM output quality degrades in a predictable, roughly linear fashion as the context window fills. It models this as a four-stage curve from PEAK to POOR, with specific percentage breakpoints. This degradation is treated as an inherent property of current LLMs that cannot be mitigated through better prompting or instructions within a session -- only by keeping usage below ~50% or resetting to a fresh context. The framework encodes these specific thresholds (50% target, 70% warning, 80% blocker) as hard engineering constraints.

## Why This Is an Assumption

The quality degradation curve is an empirical observation, not a proven law. The specific breakpoints (30%, 50%, 70%) are approximations that likely vary by: (1) model version, (2) type of content in context (code vs. conversation vs. instructions), (3) the nature of the current task, (4) how well-structured the context is. Future models may not degrade at these rates, or may degrade differently (e.g., sudden cliff rather than gradual decline). A framework making a different assumption might invest in context prioritization, attention management, or instruction reinforcement at high utilization rather than enforcing a hard ~50% ceiling.

## Implications

This assumption is the foundational justification for GSD's entire architecture. It drives: the 2-3 task limit per plan, the fresh-context-per-agent model, the context monitor hook, the plan checker's scope sanity dimension, and the TDD context budget adjustment. It means GSD will spawn more agents (consuming more total tokens across all agents) to keep each agent's context usage low. This is a deliberate trade-off: higher total token consumption for consistently higher quality per output.

## Dependencies and Conflicts

### Depends On
- The specific degradation percentages are approximately correct for current models
- Token cost of spawning many fresh agents is acceptable vs. the quality benefit
- The degradation curve is similar enough across Claude models (Opus, Sonnet, Haiku) to use the same thresholds

### Conflicts With
- Approaches that push context utilization higher with mitigation strategies
- Future models that may handle long contexts better
- Cost-optimization approaches that minimize total token consumption

### Related Patterns
- Fresh context per agent (direct response to this assumption)
- 2-3 tasks per plan (scope constraint derived from this assumption)
- Context budget rules in planner (50% target)

### Related Interceptions
- gsd-context-monitor.js injects warnings at 35% and 25% remaining
- Analysis paralysis guard (5+ reads without write = stuck signal)
