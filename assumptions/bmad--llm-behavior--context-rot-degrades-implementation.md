# Assumption: Context Growth Causes "Context Rot" That Degrades Implementation Quality

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 28-29
- **Quote**:
> - **900-1600 tokens**: Optimal range for LLM consumption. Below 900 risks ambiguity; above 1600 risks context-rot in implementation agents.

### Supporting Evidence
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 113-114
> As the conversation grows, you'll need to summarize prior rounds rather than passing the full transcript to each subagent. Aim to keep the "Discussion Context" section under 400 words — a tight summary of what's been discussed.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, Lines 15
> Investigate codebase. _Isolate deep exploration in sub-agents/tasks where available. To prevent context snowballing, instruct subagents to give you distilled summaries only._

- **File**: src/core-skills/bmad-help/SKILL.md, Lines 71
> Recommend running each skill in a **fresh context window**

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 10-11
> A distillate preserves every fact, decision, constraint, and relationship from the sources while stripping all overhead that humans need and LLMs don't.

## The Assumption

BMAD assumes that as context grows in an LLM session, output quality degrades -- a phenomenon the framework names "context-rot." This belief is quantified: specs above 1600 tokens "risk context-rot in implementation agents." The framework addresses this through multiple strategies: JIT step-file loading, 400-word context summaries in Party Mode, "distilled summaries only" from subagent investigations, fresh context windows for each skill, and the entire distillation skill whose purpose is lossless compression for LLM consumption. Context is treated as a pollutant that must be actively managed.

## Why This Is an Assumption

While there is research suggesting LLM performance degrades with very long contexts (the "lost in the middle" phenomenon), the specific claim that 1600 tokens of spec is a degradation threshold is a framework-specific belief without cited empirical basis. The opposite assumption would be that modern LLMs with 100K+ context windows handle longer contexts effectively, and that more context is generally better than less. Some frameworks deliberately provide extensive context to improve agent decision-making. The term "context-rot" implies a time/accumulation-based degradation model.

## Implications

Context management is a pervasive architectural concern across BMAD. The entire distillator skill exists to compress documents for LLM consumption. Party Mode builds context summarization into its core loop. Quick-dev sets explicit token budgets for specs. The help skill recommends fresh context windows. Subagents are instructed to return "distilled summaries only" to prevent context snowballing. This creates a framework that is unusually context-conscious, treating every token loaded into the context window as a potential quality degradation vector.

## Dependencies and Conflicts

### Depends On
- LLM quality genuinely degrades with growing context
- 1600 tokens is approximately the right threshold for spec degradation
- Compression (distillation) is genuinely lossless for LLM purposes
- Summarization preserves the information LLMs need

### Conflicts With
- Frameworks that maximize context to improve decision quality
- "More context is better" approaches to LLM prompting
- Large-context-window models designed for extended documents

### Related Patterns
- Token budget thresholds (900-1600 for specs, 400 words for summaries, 5000 for distillates)
- Fresh context window recommendation
- Distillation as lossless LLM-optimized compression
- "Distilled summaries only" from subagent investigations

### Related Interceptions
- Token count check as gate before spec approval
- Context summarization protocol in Party Mode
- JIT loading to prevent premature context accumulation

### Theory Linkage
- Context window as finite resource with quality degradation curve
- "Lost in the middle" phenomenon in LLM attention
