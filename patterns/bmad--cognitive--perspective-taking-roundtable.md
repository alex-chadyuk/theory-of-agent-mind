# Pattern: Perspective-Taking via Multi-Agent Roundtable

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: perspective-taking
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 37-86
- **Quote**:
> For each user message:
>
> ### 1. Pick the Right Voices
>
> Choose 2-4 agents whose expertise is most relevant to what the user is asking. Use your judgment -- you know each agent's role and identity from the manifest. Some guidelines:
>
> - **Simple question**: 2 agents with the most relevant expertise
> - **Complex or cross-cutting topic**: 3-4 agents from different domains
> - **User names specific agents**: Always include those, plus 1-2 complementary voices
> [...]
>
> ### 2. Build Context and Spawn
>
> For each selected agent, spawn a subagent using the Agent tool. Each subagent gets:
> [...]
> - Disagree with other agents when your expertise tells you to. Don't hedge or be polite about it.
> - If you have nothing substantive to add, say so in one sentence rather than manufacturing an opinion.
> [...]
>
> **Spawn all agents in parallel** -- put all Agent tool calls in a single response so they run concurrently.

### Additional Occurrences

**Context management** (src/core-skills/bmad-party-mode/SKILL.md, lines 112-114):
> As the conversation grows, you'll need to summarize prior rounds rather than passing the full transcript to each subagent. Aim to keep the "Discussion Context" section under 400 words -- a tight summary of what's been discussed, what positions agents have taken, and what the user seems to be driving toward.

**Elicitation persona methods** (src/core-skills/bmad-advanced-elicitation/SKILL.md, lines 127-129):
> - **Identify personas:** For single or multi-persona methods, clearly identify viewpoints, and use party members if available in memory already
> - **Critical loop behavior:** Always re-offer the 1-5,r,a,x choices after each method execution

**Retrospective party mode** (src/bmm-skills/4-implementation/bmad-retrospective/workflow.md -- referenced by agent-sm SKILL.md):
> ER | Party mode review of all work completed across an epic

## Pattern Description

BMAD implements perspective-taking by spawning multiple persona agents as independent subagent processes, each with its own identity, communication style, principles, and domain expertise. An orchestrator selects which agents are relevant to the current question, builds context for each, spawns them in parallel, and presents their unabridged responses.

Key design choices:
- **Genuine independence**: Each agent runs as a separate process to produce truly independent perspectives, not simulated ones
- **Explicit disagreement**: Agents are instructed to "disagree with other agents when your expertise tells you to" and not to "hedge or be polite about it"
- **Null response permission**: Agents can say they have nothing substantive to add rather than manufacturing an opinion
- **No synthesis**: The orchestrator presents each agent's full response without blending, paraphrasing, or condensing
- **Dynamic composition**: The orchestrator selects different agent combinations per round based on relevance

## Underlying Theory

Complex decisions benefit from multiple expert perspectives, but LLMs simulating multiple personas tend to produce converging "opinions" that feel performative rather than genuinely independent. BMAD addresses this by making the perspectives structurally independent via process isolation.

The theory also recognizes that different domains (PM, architect, developer, UX designer, QA) bring genuinely different values and priorities to bear on a problem. A PM will prioritize market fit; an architect will prioritize maintainability; a developer will prioritize implementability. These tensions are productive, but only if genuinely expressed.

## Mechanism

### Structure
1. Orchestrator receives user question
2. Orchestrator selects 2-4 relevant agents from manifest
3. Orchestrator builds context per agent (summary under 400 words + user message)
4. Orchestrator spawns all agents in parallel as independent subagents
5. Orchestrator presents each agent's full response unedited
6. Optional: orchestrator adds brief note flagging disagreements worth exploring
7. User drives follow-up (direct questions, reactions, deeper exploration)

### Enforcement
- Parallel spawning via Agent tool calls ensures process isolation
- "Never blend, paraphrase, or condense agent responses" preserves independence
- Agent prompts include "Disagree when your expertise tells you to"
- "If you have nothing substantive to add, say so in one sentence" prevents opinion manufacturing
- 400-word context summaries prevent context bloat across rounds

### Variations
- **Full party mode**: Multiple agents spawned as independent subagents
- **Solo mode** (`--solo` flag): Orchestrator roleplays all agents in a single response; must announce that responses come from one LLM so the convergence limitation is transparent
- **Model tiering** (`--model` flag): Different models can be used for different rounds based on depth requirements (haiku for brief takes, default for substantive analysis)
- **Directed spawning**: User can direct specific agents to respond to other agents' points, creating structured debate
- **Elicitation integration**: Advanced elicitation methods can invoke party members if available, blending structured critique with persona diversity

## Cross-References

### Relies On Assumptions
- A single LLM cannot genuinely simulate independent perspectives
- Different domain experts bring genuinely different values to decisions
- Process isolation produces more diverse thinking than role-playing
- Convergence of opinion is a defect, not a feature, in early-stage exploration

### Protected By Interceptions
- Anti-bias protocol (convergence detection triggers contrarian injection)
- Solo mode transparency (acknowledges limitation when subagents unavailable)
- "Don't pad" / "don't manufacture" instructions prevent noise generation

### Composes With Patterns
- Anti-bias protocol (convergence countermeasure)
- Context hygiene via 400-word summaries
- Fan-out/fan-in (parallel agent spawning)
- Model tiering (economic optimization of subagent cost)

### Instances Across Frameworks
- **Superpowers**: two-stage-review uses multiple reviewers but within a single process; BMAD's process isolation is more aggressive
- **Get-Shit-Done**: fan-out-fan-in-research spawns parallel research subagents but for information gathering, not opinion diversity
- BMAD's party mode is unique in treating perspective diversity as a first-class capability with its own skill, orchestration protocol, and anti-convergence mechanisms
