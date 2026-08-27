# Assumption: LLMs Exhibit Sequential Bias (Semantic Clustering) in Creative Output

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-brainstorming/workflow.md
- **Lines**: 13
- **Quote**:
> **Anti-Bias Protocol:** LLMs naturally drift toward semantic clustering (sequential bias). To combat this, you MUST consciously shift your creative domain every 10 ideas. If you've been focusing on technical aspects, pivot to user experience, then to business viability, then to edge cases or "black swan" events. Force yourself into orthogonal categories to maintain true divergence.

### Supporting Evidence
- **File**: src/core-skills/bmad-brainstorming/workflow.md, Lines 15-16
> **Quantity Goal:** Aim for 100+ ideas before any organization. The first 20 ideas are usually obvious - the magic happens in ideas 50-100.

- **File**: src/core-skills/bmad-brainstorming/workflow.md, Lines 11-12
> **Critical Mindset:** Your job is to keep the user in generative exploration mode as long as possible. The best brainstorming sessions feel slightly uncomfortable - like you've pushed past the obvious ideas into truly novel territory. Resist the urge to organize or conclude.

- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 10-12
> The whole point of party mode is that each agent produces a genuinely independent perspective. When one LLM roleplays multiple characters, the "opinions" tend to converge and feel performative.

## The Assumption

BMAD assumes that LLMs naturally produce semantically clustered output -- ideas that cluster around a narrow thematic neighborhood rather than exploring diverse conceptual spaces. This is named "sequential bias" and treated as an inherent LLM limitation that requires active countermeasures. The framework prescribes a specific protocol: force domain shifts every 10 ideas, aim for 100+ ideas before organization, and treat the first 20 ideas as "usually obvious." Party Mode's existence is partly justified by this same assumption: a single LLM roleplaying multiple characters produces convergent opinions.

## Why This Is an Assumption

While semantic clustering has been observed in LLM outputs, the specific claim that it constitutes a systematic "sequential bias" requiring a 10-idea rotation protocol is a framework-specific belief. The opposite assumption would be that LLMs can produce diverse, divergent ideas without structural intervention, or that diversity is better achieved through prompt engineering (e.g., "generate ideas from 5 different domains") rather than mechanical rotation protocols. The 10-idea threshold and 100+ target are specific numbers without cited empirical basis.

## Implications

The brainstorming workflow is designed as an anti-bias mechanism rather than a simple idea generation prompt. The "Anti-Bias Protocol" mandates orthogonal category shifts, creating a structured exploration pattern that overrides the LLM's natural tendencies. This also justifies Party Mode's subagent architecture: if one LLM's opinions converge, spawning independent LLM instances produces genuine diversity. The framework thus treats LLM creativity as requiring external structuring to overcome inherent limitations.

## Dependencies and Conflicts

### Depends On
- Sequential bias is a real and consistent LLM behavior
- Domain rotation every 10 ideas effectively counters the bias
- 100+ ideas is a meaningful threshold for creative diversity

### Conflicts With
- Frameworks that trust LLM creativity without structural intervention
- Prompt engineering approaches to diversity (single-prompt divergence instructions)

### Related Patterns
- Anti-Bias Protocol with 10-idea rotation
- 100+ idea quantity target
- Party Mode subagent architecture for opinion diversity
- "The first 20 ideas are usually obvious" heuristic

### Related Interceptions
- Forced domain rotation as anti-clustering interception
- Subagent spawning as anti-convergence interception

### Theory Linkage
- LLM outputs as probabilistic sampling from semantic neighborhoods
- Isolation (separate context windows) produces genuine diversity
