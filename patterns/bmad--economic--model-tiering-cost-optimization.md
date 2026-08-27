# Pattern: Model Tiering Cost Optimization

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 17-18, 84-85
- **Quote**:
> - `--model <model>` -- Force all subagents to use a specific model (e.g. `--model haiku`, `--model opus`). When omitted, choose the model that fits the round: use a faster model (like `haiku`) for brief or reactive responses, and the default model for deep or complex topics. Match model weight to the depth of thinking the round requires.
> [...]
> **Spawn all agents in parallel** -- put all Agent tool calls in a single response so they run concurrently. If `--model` was specified, use that model for all subagents. Otherwise, pick the model that matches the round -- faster/cheaper models for brief takes, the default for substantive analysis.

### Additional Occurrences

**Solo mode as cost alternative** (src/core-skills/bmad-party-mode/SKILL.md, lines 19):
> - `--solo` -- Run without subagents. Instead of spawning independent agents, roleplay all selected agents yourself in a single response. This is useful when subagents aren't available, when speed matters more than independence, or when the user just prefers it.

**Different LLM recommendation** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, line 443):
> **Tip:** For best results, run `code-review` using a **different** LLM than the one that implemented this story.

**Quick Flow as lightweight alternative** (docs/reference/workflow-map.md, lines 66-72):
> ## Quick Flow (Parallel Track)
> Skip phases 1-3 for small, well-understood work.
> | Workflow | Purpose | Produces |
> | `bmad-quick-dev` | Unified quick flow -- clarify intent, plan, implement, review, and present | `spec-*.md` + code |

**One-shot as minimal ceremony** (src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 57-58):
> **a) One-shot** -- zero blast radius: no plausible path by which this change causes unintended consequences elsewhere. Clear intent, no architectural decisions.

**Review layer reduction** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 7):
> 1. If `{review_mode}` = `"no-spec"`, note to the user: "Acceptance Auditor skipped -- no spec file provided."

## Pattern Description

BMAD implements cost-quality tradeoffs through several mechanisms that allow users to trade thoroughness for speed and cost:

1. **Model tiering**: Party mode allows specifying a model flag. Without it, the orchestrator dynamically selects model weight: "faster/cheaper models for brief takes, the default for substantive analysis." This matches model capability to task complexity.

2. **Solo mode**: Party mode's `--solo` flag trades independence (separate subagent processes) for speed (single LLM response). The tradeoff is explicitly acknowledged: convergence risk increases but latency decreases.

3. **Quick Flow bypass**: The entire 4-phase lifecycle can be bypassed via quick-dev for "small, well-understood work," trading planning rigor for implementation speed.

4. **One-shot routing**: Within quick-dev, zero-blast-radius changes can use the one-shot path with only a single adversarial review (vs. three parallel reviewers), trading review thoroughness for speed.

5. **Review layer reduction**: Code review in no-spec mode skips the Acceptance Auditor, reducing review cost when no spec exists.

## Underlying Theory

Not all tasks require the same level of ceremony, model capability, or review thoroughness. The cost of full-lifecycle treatment for a minor change exceeds the cost of the change itself. BMAD addresses this by providing graduated cost-quality paths:

- **Full lifecycle**: Maximum quality, maximum cost (phases 1-4 with all gates)
- **Quick Flow**: Moderate quality, moderate cost (clarify-plan-implement-review in one pass)
- **One-shot**: Minimum quality, minimum cost (implement + single adversarial review)

The model tiering in party mode extends this to individual interactions: using a cheaper model for brief responses and a more capable model for deep analysis.

## Mechanism

### Structure
- Three ceremony levels: full lifecycle > quick flow > one-shot
- Three review levels: three parallel reviewers > single adversarial review > none
- Dynamic model selection: per-round model weight matching in party mode
- Solo mode: trade subagent independence for single-process speed
- Blast radius assessment drives routing to appropriate ceremony level

### Enforcement
- Blast radius check in quick-dev step-01 determines one-shot vs. plan-code-review routing
- "When uncertain whether blast radius is truly zero, choose this path" defaults to higher ceremony
- Model flag is optional -- dynamic selection is the default
- Solo mode explicitly announces its limitation to maintain transparency

### Variations
- **Party mode**: Per-round model selection based on thinking depth required
- **Quick Flow vs. full lifecycle**: Workflow-level ceremony selection
- **One-shot vs. plan-code-review**: Task-level ceremony selection within quick flow
- **No-spec review**: Layer-level reduction within code review

## Cross-References

### Relies On Assumptions
- Task complexity varies and ceremony should match complexity
- Cheaper/faster models are adequate for brief or reactive tasks
- Blast radius is assessable and zero-blast-radius changes exist
- Users can make informed cost-quality tradeoff decisions

### Protected By Interceptions
- "When uncertain, choose the higher-ceremony path" default to safety
- Solo mode transparency announcement prevents hidden quality reduction
- Blast radius assessment gates one-shot routing
- Dynamic model selection prevents universal over-spending

### Composes With Patterns
- Perspective-taking roundtable (model tiering applied to subagent spawning)
- Parallel review layers (layer reduction as cost optimization)
- Four-phase lifecycle pipeline (Quick Flow as bypass)
- HALT condition escalation (escalation from one-shot to plan-code-review on non-zero blast radius)

### Instances Across Frameworks
- **Get-Shit-Done**: discovery-level-protocol provides graduated task depth but without model tiering
- **Superpowers**: No explicit cost-quality tradeoff mechanisms
- BMAD is unique in implementing cost optimization at multiple levels simultaneously (model selection, ceremony level, review thoroughness)

## Economic Attributes
- **Cost Tier**: variable (low for one-shot/haiku to high for full lifecycle/opus)
- **When to Skip**: Use one-shot for zero-blast-radius changes; use quick-dev for small features; use full lifecycle only for significant features
- **Tradeoff**: Lower ceremony reduces cost and latency but increases risk of missed issues; lower model tier reduces cost but may produce shallower analysis
