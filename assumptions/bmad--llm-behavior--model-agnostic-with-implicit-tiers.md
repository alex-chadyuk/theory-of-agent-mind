# Assumption: Model-Agnostic Design With Implicit Capability Tiers

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 18-19
- **Quote**:
> - `--model <model>` -- Force all subagents to use a specific model (e.g. `--model haiku`, `--model opus`). When omitted, choose the model that fits the round: use a faster model (like `haiku`) for brief or reactive responses, and the default model for deep or complex topics. Match model weight to the depth of thinking the round requires.

### Supporting Evidence

**Anthropic model names as the implicit reference tier:**
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Line 85
> If `--model` was specified, use that model for all subagents. Otherwise, pick the model that matches the round -- faster/cheaper models for brief takes, the default for substantive analysis.

**Code review assumes uniform capability across models for adversarial analysis:**
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 13-26
> Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` -- one per reviewer role below -- and HALT. Ask the user to run each in a separate session (ideally a different LLM) and paste back the findings.

**Cross-model review recommendation assumes model diversity, not model specificity:**
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Line 443
> **Tip:** For best results, run `code-review` using a **different** LLM than the one that implemented this story.

**No model-specific instructions anywhere in workflow files:**
- All workflow files (bmad-dev-story, bmad-quick-dev, bmad-code-review, bmad-sprint-planning, bmad-create-story, etc.) contain zero references to specific model capabilities, context window sizes, or model-dependent behavior.

## The Assumption

BMAD assumes its instructions work across all capable LLMs while implicitly revealing that Anthropic models (Haiku, Opus) are the reference implementation. The framework is structurally model-agnostic: no workflow file conditions its behavior on which model is running, no step adjusts its complexity or token budget based on model capability, and the cross-model review recommendation ("ideally a different LLM") actively encourages model diversity. Yet the only model names that appear anywhere in the framework are Anthropic's -- "haiku" and "opus" -- used as examples of the fast/cheap and deep/expensive tiers respectively. No OpenAI, Google, or other provider models are mentioned.

This creates a two-layer assumption: (1) the framework's instructions are model-agnostic and should work with any sufficiently capable LLM, and (2) the framework was designed and tested against Anthropic models, and the implicit capability expectations (multi-step workflow adherence, persona maintenance, adversarial review quality, structured output) reflect what those models can do.

## Why This Is an Assumption

The alternative would be either explicit model-specificity (different instructions for different models, as some frameworks do) or true model-agnosticism with no provider references at all. BMAD occupies a middle ground: it never says "this requires Claude" or "if using GPT, adjust X," but its sole examples use Anthropic model names, suggesting the authors assume Anthropic-tier capability. The question is whether BMAD's demanding instructions -- persona persistence across skill invocations, multi-step workflow adherence without drift, adversarial review with "extreme skepticism," structured XML tag interpretation -- actually work equivalently across models. Some models may handle `<critical>` XML tags differently, may not maintain persona as reliably, or may not follow the emphasis hierarchy (NEVER/ALWAYS/MUST) with the same compliance levels.

A framework making the explicitly model-agnostic assumption would either avoid all provider references or would test and document cross-model compatibility. A framework making the model-specific assumption would include model-conditional logic.

## Implications

1. **Portability risk**: Users who run BMAD with non-Anthropic models may encounter unexpected behavior if those models handle emphasis patterns, XML tags, persona persistence, or multi-step workflows differently. The framework provides no guidance for cross-model adaptation.

2. **Capability floor**: The framework's demanding compliance requirements (persona persistence, adversarial review quality, continuous execution without pause) implicitly define a capability floor. Models below this floor will fail in ways the framework does not diagnose or handle -- there is no "your model may not support this" fallback.

3. **Party Mode as the revealing case**: Party Mode is the only skill that explicitly routes on model capability, and it uses Anthropic model names to do so. This reveals that the authors think about model tiers but chose not to embed tier-awareness into the rest of the framework -- either because they consider it unnecessary or because the framework was designed for a single-vendor context.

4. **Cost optimization is model-tier-aware but not model-name-aware**: The framework distinguishes "faster/cheaper" from "deep/complex" models conceptually but uses Anthropic-specific names (haiku, opus) as the examples. A user on a different provider must mentally map these tiers to their own model lineup.

## Dependencies and Conflicts

### Depends On
- All target LLMs interpret emphasis markers (NEVER/ALWAYS/MUST/CRITICAL) similarly
- All target LLMs can maintain persona across skill invocations
- All target LLMs can follow multi-step workflows without significant drift
- All target LLMs interpret `<critical>` XML tags as high-priority markers

### Conflicts With
- Frameworks that include model-specific instructions or capability checks
- The implicit Anthropic-centricity may conflict with multi-vendor deployments
- The model-tiering assumption in Party Mode assumes a specific cost/capability tradeoff curve

### Related Patterns
- Model tiering in Party Mode (cost optimization through model selection)
- Cross-model code review (diversity as quality mechanism)
- Parallel review layers (assume all models can perform adversarial analysis)

### Related Interceptions
- --model flag as user override for model selection
- "Ideally a different LLM" as cross-model diversity recommendation

### Theory Linkage
- Relates to the broader question of whether LLM instruction-following is a universal capability or model-specific
- Contrasts with Superpowers' explicit "parahuman" model which theorizes about LLM psychology generally rather than testing model-specific responses
- The Anthropic-implicit design reflects the practical reality that framework authors test against their primary model and assume portability
