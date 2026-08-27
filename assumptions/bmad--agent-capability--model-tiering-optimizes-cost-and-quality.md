# Assumption: Model Tiering Optimizes Cost Without Sacrificing Quality

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 18
- **Quote**:
> - `--model <model>` — Force all subagents to use a specific model (e.g. `--model haiku`, `--model opus`). When omitted, choose the model that fits the round: use a faster model (like `haiku`) for brief or reactive responses, and the default model for deep or complex topics. Match model weight to the depth of thinking the round requires.

### Supporting Evidence
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 85
> If `--model` was specified, use that model for all subagents. Otherwise, pick the model that matches the round — faster/cheaper models for brief takes, the default for substantive analysis.

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 443
> **Tip:** For best results, run `code-review` using a **different** LLM than the one that implemented this story.

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 25-26
> Launch three subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` — one per reviewer role below — and HALT. Ask the user to run each in a separate session (ideally a different LLM) and paste back the findings.

## The Assumption

BMAD assumes that different LLM models are appropriate for different task complexities, and that the orchestrator can and should dynamically select model tiers (e.g., Haiku for brief responses, the default/Opus for deep analysis). Additionally, BMAD assumes that using a DIFFERENT LLM for code review than for implementation produces better review quality, implying that model diversity reduces blind spots.

## Why This Is an Assumption

This assumes that (1) cheaper/faster models are genuinely adequate for simpler tasks without meaningful quality loss, (2) the orchestrator can accurately judge which model tier a task requires, and (3) different LLMs have meaningfully different blind spots such that cross-model review catches more issues. The opposite assumption would be that the best available model should always be used (maximizing quality regardless of cost), or that model selection is too nuanced for an orchestrator to decide dynamically. Some frameworks simply use one model for everything, avoiding the complexity of model routing.

## Implications

Party Mode includes dynamic model selection logic as a core orchestration responsibility. Code review workflows explicitly recommend cross-model review ("ideally a different LLM"), creating a workflow that assumes users have access to multiple LLM providers. This model-diversity assumption shapes the code review architecture: the fallback for no subagents tells users to "run each in a separate session (ideally a different LLM)," turning a technical limitation into a quality opportunity.

## Dependencies and Conflicts

### Depends On
- Multiple LLM models are accessible to the user/platform
- The orchestrator can accurately assess task complexity
- Model quality differences are predictable enough to route on

### Conflicts With
- Single-model frameworks that optimize for consistency
- Environments with only one LLM provider available

### Related Patterns
- Party Mode dynamic model selection
- Cross-model code review recommendation
- Subagent model routing

### Related Interceptions
- --model flag as user override for automatic model selection

### Theory Linkage
- Model diversity as blind-spot coverage
- Cost optimization through task-appropriate model selection
