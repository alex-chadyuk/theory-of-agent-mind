# Assumption: All Pipeline Stages Can Be Executed by the Same Model Without Capability Tiering

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 1-310 (entire file)
- **Quote**: (absence)
> The entire specify command template contains no mention of model selection, model tier, model capability requirements, or recommendations for which model to use. The same is true for all other command templates.

### Supporting Evidence
- Absence across all command files: plan.md, tasks.md, implement.md, clarify.md, analyze.md, checklist.md, constitution.md — none reference model selection, tier, or capability requirements.
- **File**: AGENTS.md, lines 28-55 — The agent support table lists 28+ agents with different underlying models (Claude, Gemini, GPT, Qwen, Kimi, etc.) but makes no recommendation about which is better for which task.
- **File**: spec-driven.md, lines 375-380 — "Consistency Across LLMs: Different AI models produce architecturally compatible code" — explicitly claims uniformity across LLMs rather than acknowledging capability differences.
- Contrast with superpowers' explicit tiering: "Use the least powerful model that can handle each role to conserve cost" (SKILL.md) — Spec Kit has no equivalent guidance.

## The Assumption

Spec Kit makes no distinction between model capabilities across pipeline stages. The same template is used whether the agent runs Claude Opus, Gemini Flash, or a less capable model. There is no guidance that complex stages (like implement, which requires reading multiple documents and generating code) might benefit from a more capable model than simpler stages (like tasks, which is primarily organizational). The framework implicitly assumes uniform capability is either true or irrelevant.

## Why This Is an Assumption

Different pipeline stages have dramatically different cognitive demands. Specification (creative synthesis from vague descriptions) requires different capabilities than implementation (code generation from detailed plans) or analysis (systematic cross-document comparison). Superpowers explicitly tiers tasks: mechanical implementation on cheap models, planning on standard models, complex reasoning on capable models. A framework making a different assumption would provide model recommendations per stage or dynamically adjust template complexity based on detected model capability.

## Implications

This assumption means that the framework provides no guidance for cost optimization (using cheaper models for simpler tasks) or quality optimization (reserving expensive models for complex tasks). Users who want to optimize cost or quality must figure out the model assignment on their own. It also means the framework cannot explain quality variance: if implement produces poor output, the framework cannot distinguish between "the template needs improvement" and "the model is too weak for this task."

## Dependencies and Conflicts

### Depends On
- All models in the supported agent list can handle all pipeline stages adequately
- Quality variance across models is small enough to be negligible
- Users will naturally use capable enough models for complex tasks

### Conflicts With
- superpowers' explicit three-tier model selection (cheap/standard/capable)
- get-shit-done's model tiering for different task complexity levels
- Cost optimization strategies that use minimal-capability models per task
- Observable reality that models differ significantly in reasoning depth

### Related Patterns
- Agent-agnostic design principle (no model preferences)
- Uniform template pattern (same template regardless of model)

### Related Interceptions
- None. No mechanism exists to detect model capability or adjust behavior accordingly.
