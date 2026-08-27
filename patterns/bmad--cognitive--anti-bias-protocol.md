# Pattern: Anti-Bias Protocol

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: self-interrogation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-brainstorming/workflow.md
- **Lines**: 13-17
- **Quote**:
> **Anti-Bias Protocol:** LLMs naturally drift toward semantic clustering (sequential bias). To combat this, you MUST consciously shift your creative domain every 10 ideas. If you've been focusing on technical aspects, pivot to user experience, then to business viability, then to edge cases or "black swan" events. Force yourself into orthogonal categories to maintain true divergence.
>
> **Quantity Goal:** Aim for 100+ ideas before any organization. The first 20 ideas are usually obvious - the magic happens in ideas 50-100.

### Additional Occurrences

**Party mode independent thinking** (src/core-skills/bmad-party-mode/SKILL.md, lines 10-12):
> The whole point of party mode is that each agent produces a genuinely independent perspective. When one LLM roleplays multiple characters, the "opinions" tend to converge and feel performative. By spawning each agent as its own subagent process, you get real diversity of thought -- agents that actually disagree, catch things the others miss, and bring their authentic expertise to bear.

**Party mode convergence detection** (src/core-skills/bmad-party-mode/SKILL.md, lines 117-118):
> - **Agents are all saying the same thing**: Bring in a contrarian voice, or ask a specific agent to play devil's advocate by framing the prompt that way.

**Review isolation** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 2-4):
> - The Blind Hunter subagent receives NO project context -- diff only.
> - The Edge Case Hunter subagent receives diff and project read access.
> - The Acceptance Auditor subagent receives diff, spec, and context docs.

**Quick-dev review independence** (src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 5):
> - Review subagents get NO conversation context.

## Pattern Description

BMAD explicitly recognizes and counteracts known LLM biases through structural interventions. The pattern manifests in two main forms:

1. **Semantic clustering countermeasure**: During brainstorming, the agent is instructed to forcibly shift creative domains every 10 ideas. This is a direct counter to the LLM tendency to generate variations on a theme rather than truly diverse ideas. The 100+ idea target exploits the observation that obvious ideas come first and novel ones emerge only after the obvious space is exhausted.

2. **Opinion convergence countermeasure**: In multi-agent scenarios (party mode), BMAD spawns each agent as a separate subagent process specifically to prevent the "one LLM roleplaying multiple characters" convergence problem. In code review, each reviewer gets a deliberately different information set (diff-only vs. diff+project vs. diff+spec+context) to produce structurally independent perspectives.

## Underlying Theory

LLMs have systematic biases that distort their output:
- **Sequential/semantic bias**: Generated ideas cluster around the same semantic space, producing variations rather than diverse alternatives
- **Convergence bias**: When simulating multiple perspectives, a single LLM tends to produce agreement rather than genuine disagreement
- **Anchoring bias**: Once a solution direction is established, subsequent reasoning anchors to it

BMAD treats these as known engineering constraints, not philosophical problems. The framework does not try to make the LLM "think differently" -- it structures the environment to make convergence structurally difficult.

## Mechanism

### Structure
- **Domain rotation**: Every N ideas, forcibly switch to an orthogonal category
- **Process isolation**: Spawn separate subagent processes for independent perspectives
- **Information asymmetry**: Give different reviewers different information sets
- **Quantity pressure**: Demand high volumes (100+) to push past obvious clusters

### Enforcement
- Brainstorming: Explicit rule with "MUST" language and specific trigger (every 10 ideas)
- Party mode: Architectural enforcement via separate subagent processes
- Code review: Information isolation via rule ("receives NO project context")
- Solo mode fallback: When subagents are unavailable, party mode can run in `--solo` mode but must announce that responses come from one LLM, making the convergence risk transparent

### Variations
- **Brainstorming**: Self-directed domain rotation (the agent monitors its own output patterns)
- **Party mode**: Process-level isolation (separate subagents) or explicit solo-mode acknowledgment
- **Code review**: Information-level isolation (different context per reviewer)
- **Adversarial review**: Attitude-level divergence ("cynical, jaded reviewer with zero patience")

## Cross-References

### Relies On Assumptions
- LLMs exhibit systematic semantic clustering in generative tasks
- A single LLM cannot genuinely simulate independent perspectives
- Information asymmetry produces more diverse reviews than identical context
- Obvious ideas come first; novel ideas emerge only after volume pressure

### Protected By Interceptions
- Domain rotation trigger every 10 ideas
- Separate subagent spawning prevents single-model convergence
- "NO conversation context" for review subagents prevents anchoring
- Convergence detection with contrarian injection in party mode

### Composes With Patterns
- Perspective-taking via multi-agent roundtable (party mode)
- Parallel review layers (code review fan-out)
- Context isolation (different information sets per agent)

### Instances Across Frameworks
- **Superpowers**: anti-rationalization-defense addresses a related concern (the tendency to justify past decisions) but focuses on post-hoc rationalization rather than generative bias
- **Superpowers**: self-interrogation-via-red-flags provides a checklist-based counterpart; BMAD's anti-bias protocol is more structurally enforced
- BMAD is unique in explicitly naming "sequential bias" as an LLM failure mode and prescribing domain rotation as the countermeasure
