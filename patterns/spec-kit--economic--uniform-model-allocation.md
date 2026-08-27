# Pattern: Uniform Model Allocation (No Tiering)

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: resource-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 1-14
- **Quote**:
> description: Create or update the feature specification from a natural language feature description.
> handoffs:
>   - label: Build Technical Plan
>     agent: speckit.plan
>     prompt: Create a plan for the spec. I am building with...
>   - label: Clarify Spec Requirements
>     agent: speckit.clarify
>     prompt: Clarify specification requirements

### Additional Occurrences
- **All command files** (specify.md, clarify.md, plan.md, tasks.md, implement.md, analyze.md, checklist.md): None contain any reference to model selection, model tiering, model capability requirements, or cost-per-token considerations. Every command uses the same undifferentiated `{SCRIPT}` and `{AGENT_SCRIPT}` invocation pattern with no model-specific routing.
- **README.md, lines 112-115**: The `specify init` command accepts `--ai <agent>` to select the host agent (Claude, Copilot, Gemini, etc.), but this selects the platform, not the model tier within a platform.
- **knowledge-base/frameworks/spec-kit.md, lines 228-230**: "Spec Kit does not use multi-agent orchestration internally. It is designed to work with a single AI agent at a time."
- **spec-driven.md, lines 35-36**: "AI capabilities have reached a threshold where natural language specifications can reliably generate working code."

## Pattern Description

Spec Kit makes zero distinctions between model capability tiers across its entire pipeline. Every command -- from the cognitively demanding specification and clarification phases to the mechanically straightforward task execution phase -- uses whatever single model the host agent provides. There is no concept of routing high-reasoning work to a more capable (expensive) model and mechanical execution to a cheaper one.

This is an implicit economic choice with significant implications. The framework assumes that the model executing specification-level reasoning is the same model executing file creation tasks. It neither optimizes for cost (by routing simple tasks to cheaper models) nor for quality (by reserving the most capable model for critical reasoning phases).

## Underlying Theory

Spec Kit's uniform allocation reflects two beliefs:

1. **Model selection is the user's problem, not the framework's.** By being agent-agnostic across 28+ platforms, Spec Kit delegates the cost-quality decision entirely to the user's choice of AI agent and subscription tier. The framework trusts that whatever model the user brings is sufficient for all phases.

2. **Template structure compensates for model variation.** Rather than requiring a powerful model for complex reasoning, Spec Kit uses highly constrained templates, checklists, and taxonomies to reduce the cognitive demand on any individual model. The framework's value proposition is that structured prompts make even mid-tier models produce acceptable output.

Without this pattern, the framework would need to couple to specific provider APIs, breaking its agent-agnostic design principle.

## Mechanism

### Structure
1. User selects an AI agent platform at project init time (`specify init --ai <agent>`)
2. All slash commands are transpiled into that agent's format
3. Every command executes on the same model -- no routing, no tiering, no delegation
4. Quality variance between phases is managed through template constraints, not model selection

### Enforcement
This pattern is enforced through absence -- there is simply no infrastructure for model routing. The command frontmatter defines handoffs between commands but never specifies which model should handle the next command. The `{SCRIPT}` mechanism invokes shell scripts for file operations, but model selection is never parameterized.

### Variations
- The `/speckit.plan` command mentions "dispatch research agents" (plan.md, line 119), which could theoretically use different models if the host agent supports sub-agents. However, this relies entirely on the host agent's capability, not on Spec Kit's design.
- Extensions like MAQA add multi-agent orchestration externally, but this is outside the core framework.

## Cross-References

### Relies On Assumptions
- That template structure can substitute for model capability
- That the user's chosen model is sufficient for all pipeline phases
- That agent-agnosticism is more valuable than cost optimization

### Protected By Interceptions
- None specific to model allocation; quality is protected by checklist validation loops and the analyze command instead

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (compensates for potentially weaker models by limiting what they must reason about)
- spec-kit--economic--optional-quality-layers (allows users to add quality gates if their model produces lower-quality output)

### Instances Across Frameworks
- **Superpowers**: Uses explicit three-tier model routing -- Opus/Sonnet/Haiku for different task complexities -- making model economics a first-class design concern.
- **Get-Shit-Done (GSD)**: Recommends Opus for planning/verification and Sonnet for implementation, creating a two-tier economic model. The orchestrator explicitly budgets which model handles which phase.

### Theory Linkage
Reflects a platform-layer economic philosophy: Spec Kit operates at the prompt/template layer and deliberately avoids coupling to the infrastructure layer where model selection lives. This is analogous to how web frameworks don't specify which CPU their server should run on.

## Economic Attributes
- **Cost Tier**: variable -- entirely dependent on user's model choice; could be the cheapest or most expensive option
- **When to Skip**: Not applicable (this is an architectural decision, not a toggle)
- **Tradeoff**: Gains agent-agnosticism and simplicity (supports 28+ agents with zero model-specific code). Sacrifices potential cost savings from routing simple tasks to cheaper models, and potential quality gains from reserving top-tier models for reasoning-heavy phases.
