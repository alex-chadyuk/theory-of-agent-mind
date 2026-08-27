# Assumption: A Single LLM Roleplaying Multiple Characters Produces Convergent Opinions

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 10-12
- **Quote**:
> The whole point of party mode is that each agent produces a genuinely independent perspective. When one LLM roleplays multiple characters, the "opinions" tend to converge and feel performative. By spawning each agent as its own subagent process, you get real diversity of thought — agents that actually disagree, catch things the others miss, and bring their authentic expertise to bear.

### Supporting Evidence
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 117-118
> **Agents are all saying the same thing**: Bring in a contrarian voice, or ask a specific agent to play devil's advocate by framing the prompt that way.

- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 19
> `--solo` — Run without subagents. Instead of spawning independent agents, roleplay all selected agents yourself in a single response.

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 10-12
> The Blind Hunter subagent receives NO project context — diff only.
> The Edge Case Hunter subagent receives diff and project read access.
> The Acceptance Auditor subagent receives diff, spec, and context docs.

## The Assumption

BMAD assumes that a single LLM generating multiple persona responses within one context window produces "performative" diversity -- opinions that superficially differ but fundamentally converge because they share the same underlying probability distribution. True independence requires physically separate LLM instances (subagents) with isolated context windows. This is the foundational justification for Party Mode's subagent architecture and for the code review workflow's parallel reviewer structure.

## Why This Is an Assumption

This is a theoretical claim about LLM output distributions that has not been rigorously proven. The opposite assumption would be that prompt engineering can produce genuinely diverse perspectives from a single LLM -- for instance, by providing different personas with different instruction sets and asking them to disagree. Some multi-persona prompting techniques achieve meaningful diversity without separate instances. The claim that convergence is inherent to single-instance generation (rather than an artifact of specific prompting) is a strong theoretical position.

## Implications

Party Mode's entire architecture is built on this assumption: the orchestrator never generates agent responses itself (in default mode) precisely because of this convergence belief. The code review workflow takes this further by giving each reviewer subagent DIFFERENT context (Blind Hunter gets diff only, Edge Case Hunter gets diff + project, Acceptance Auditor gets diff + spec + context), combining opinion independence with information independence. The --solo mode is explicitly positioned as inferior: "Announce solo mode on activation so the user knows responses come from one LLM." This creates a transparency obligation around the quality limitation.

## Dependencies and Conflicts

### Depends On
- Single-LLM multi-persona outputs genuinely converge
- Separate LLM instances genuinely produce independent outputs
- Context isolation is sufficient for opinion independence
- Information asymmetry (different inputs per reviewer) further increases independence

### Conflicts With
- Multi-persona prompting techniques that achieve diversity in single context
- Frameworks that use single-LLM roleplay as a sufficient diversity mechanism

### Related Patterns
- Party Mode subagent architecture
- Code review 3-layer parallel review with different context per reviewer
- --solo mode with explicit quality disclaimer
- Orchestrator prohibition on generating agent responses

### Related Interceptions
- "Never generate agent responses yourself" as anti-convergence interception
- "Announce solo mode on activation" as transparency interception

### Theory Linkage
- Shared probability distribution produces correlated outputs
- Context isolation as a mechanism for output independence
