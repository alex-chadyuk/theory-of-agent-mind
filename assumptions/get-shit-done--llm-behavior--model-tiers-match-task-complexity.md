# Assumption: Different Models Are Optimally Suited to Different Agent Roles

## Metadata
- **Framework**: get-shit-done
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/model-profiles.md
- **Lines**: 1-65
- **Quote**:
> **balanced** (default) - Smart allocation
> - Opus only for planning (where architecture decisions happen)
> - Sonnet for execution and research (follows explicit instructions)
> - Sonnet for verification (needs reasoning, not just pattern matching)

### Supporting Evidence
- **File**: get-shit-done/references/model-profiles.md, lines 121-140 — Design rationale explaining why each agent role gets a specific tier
- **File**: get-shit-done/references/model-profiles.md, lines 122-124 — "Planning involves architecture decisions, goal decomposition, and task design. This is where model quality has the highest impact."
- **File**: get-shit-done/references/model-profiles.md, lines 126-127 — "Executors follow explicit PLAN.md instructions. The plan already contains the reasoning; execution is implementation."
- **File**: get-shit-done/references/model-profiles.md, lines 7-21 — Profile table mapping 12 agent types across 4 profiles (quality, balanced, budget, inherit)

## The Assumption

GSD assumes a hierarchy of cognitive demand across agent roles: planning > execution > verification > mapping. It maps this hierarchy to model tiers: Opus for decisions requiring "reasoning," Sonnet for tasks that "follow explicit instructions," Haiku for "read-only exploration and pattern extraction." This assumes that the cognitive demands of different agent roles are sufficiently different to warrant different model tiers, and that cheaper models can reliably handle execution when given sufficiently detailed plans. The "balanced" default profile makes this the standard experience for most users.

## Why This Is an Assumption

The relationship between model tier and task-role performance is empirical and evolving. Sonnet may struggle with execution tasks that encounter unexpected complexity not anticipated by the plan. Haiku may miss subtle issues in verification that Sonnet would catch. The hierarchy also assumes that plans fully externalize the reasoning, so execution is purely mechanical -- but in practice, executors constantly make micro-decisions about implementation details. A framework making the opposite assumption might use the strongest model for all roles (the "quality" profile) or might determine model assignment dynamically based on task complexity rather than role.

## Implications

This creates a cost-optimization architecture: GSD uses expensive models (Opus) only where it believes reasoning quality matters most, and cheaper models elsewhere. For the default "balanced" profile, only the planner gets Opus; all other agents run on Sonnet or Haiku. This reduces total API costs but introduces quality risk when execution encounters scenarios the plan didn't anticipate. The four-profile system (quality, balanced, budget, inherit) gives users control, but the default "balanced" encodes GSD's assumption about where quality matters most.

## Dependencies and Conflicts

### Depends On
- Plans externalize enough reasoning that executors truly just "follow instructions"
- Model capability gaps between tiers are significant enough to matter for cost optimization
- Verification can be done reliably by Sonnet rather than requiring Opus-level reasoning

### Conflicts With
- "Use the best model everywhere" approaches (like GSD's own "quality" profile)
- Dynamic model selection based on runtime task complexity
- Approaches where the executor is the most important role (since it actually writes code)

### Related Patterns
- Model profile system (quality, balanced, budget, inherit)
- Per-agent model overrides in config.json
- Plan-as-prompt pattern (enables simpler execution model)

### Related Interceptions
- resolve-model command in orchestrators determines model before spawning
- inherit profile defers to runtime's model selection (avoids Anthropic-specific model calls)
