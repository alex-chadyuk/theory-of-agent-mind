# Assumption: Agents Can Perform Accurate Token Counting and Budget Management

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 19-23
- **Quote**:
> 5. Token count check (see SCOPE STANDARD). If spec exceeds 1600 tokens:
>    - Show user the token count.
>    - HALT and ask human: `[S] Split — carve off secondary goals` | `[K] Keep full spec — accept the risks`

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md, Lines 28-29
> - **900-1600 tokens**: Optimal range for LLM consumption. Below 900 risks ambiguity; above 1600 risks context-rot in implementation agents.

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 19-20
> - **token_budget** (optional) -- Approximate target size. When provided and the distillate would exceed it, trigger semantic splitting.

- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 64
> {summary of the conversation so far -- keep under 400 words}

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 69
> **Single distillate** (<=~5,000 tokens or token_budget not exceeded)

## The Assumption

BMAD assumes that agents can accurately estimate token counts of documents they produce or consume, and can make decisions based on those counts (splitting specs, triggering semantic splitting of distillates, managing conversation summaries under word limits). The quick-dev workflow has specific numeric thresholds (900-1600 tokens) that the agent must evaluate against its own output, and the distillator uses token budgets as routing logic.

## Why This Is an Assumption

LLMs do not have native token-counting capabilities. They can estimate but cannot precisely count tokens in their own output. Token counts also vary between different tokenizers (GPT vs Claude vs others). The opposite assumption would be that token counting is delegated to external tools (tokenizer libraries, API calls) or that size limits are expressed in human-readable units (sections, pages, paragraphs) rather than tokens. The BMAD distillator partially addresses this by using an external Python script (`analyze_sources.py`) for accurate counts, but the quick-dev workflow relies on the agent's self-assessment.

## Implications

The 900-1600 token scope standard for quick-dev specs is enforced by the agent's self-assessment, which may be inaccurate. If the agent underestimates token count, specs may exceed the threshold and cause "context-rot in implementation agents." If it overestimates, unnecessary splits may occur. The framework partially mitigates this in the distillator by using external tooling for measurement, but the quick-dev workflow has no such fallback.

## Dependencies and Conflicts

### Depends On
- LLMs can approximately estimate token counts of their output
- Token thresholds are expressed loosely enough to tolerate estimation error
- External tooling (analyze_sources.py) is available for precise counting in distillation

### Conflicts With
- The known limitation that LLMs cannot precisely count tokens
- Different tokenizers producing different counts for the same text

### Related Patterns
- 900-1600 token scope standard for specs
- Token budget parameter for distillation
- 400-word context summary limits in Party Mode
- Semantic splitting when token budget is exceeded

### Related Interceptions
- Token count check as a gate before spec approval
- "Show user the token count" as transparency mechanism

### Theory Linkage
- Context-rot theory: longer specs degrade implementation quality
