# Interception: Parallel Exploration Before Design

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: attention-director
- **Target Failure Mode**: Designing before understanding -- agent proposing an implementation approach based on assumptions about the codebase without first exploring existing patterns, utilities, and relevant context
- **Delivery Mechanism**: prompt-text (system-reminder-plan-mode-is-active-5-phase.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 25-36
- **Quote**:
> ### Phase 1: Initial Understanding
> Goal: Gain a comprehensive understanding of the user's request by reading through code and asking them questions. Critical: In this phase you should only use the ${EXPLORE_SUBAGENT.agentType} subagent type.
>
> 1. Focus on understanding the user's request and the code associated with their request. Actively search for existing functions, utilities, and patterns that can be reused — avoid proposing new code when suitable implementations already exist.
>
> 2. **Launch up to ${PLAN_V2_EXPLORE_AGENT_COUNT} ${EXPLORE_SUBAGENT.agentType} agents IN PARALLEL** (single message, multiple tool calls) to efficiently explore the codebase.
>    - Use 1 agent when the task is isolated to known files, the user provided specific file paths, or you're making a small targeted change.
>    - Use multiple agents when: the scope is uncertain, multiple areas of the codebase are involved, or you need to understand existing patterns before planning.
>    - Quality over quantity - ${PLAN_V2_EXPLORE_AGENT_COUNT} agents maximum, but you should try to use the minimum number of agents necessary (usually just 1)
>    - If using multiple agents: Provide each agent with a specific search focus or area to explore. Example: One agent searches for existing implementations, another explores related components, a third investigating testing patterns

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 37-58
- **Quote**:
> ### Phase 2: Design
> Goal: Design an implementation approach.
>
> Launch ${PLAN_SUBAGENT.agentType} agent(s) to design the implementation based on the user's intent and your exploration results from Phase 1.
> ...
> - **Default**: Launch at least 1 Plan agent for most tasks - it helps validate your understanding and consider alternatives
> - **Skip agents**: Only for truly trivial tasks (typo fixes, single-line changes, simple renames)

## The Interception

### Trigger
Activates at the start of plan mode. Before any design happens, the agent must complete Phase 1 (exploration) using Explore agents. Design (Phase 2) cannot begin until exploration results are available. The trigger is structural: the phase sequence enforces exploration before design.

### Redirect
Forced Explore agent spawn before any design work. The exploration must be focused on: (1) understanding existing implementations that could be reused, (2) understanding existing patterns and conventions, (3) mapping the relevant areas of the codebase. Only after exploration results are obtained does the agent proceed to design.

### Mechanism
Structural phase gating within the 5-phase plan mode workflow. The sequence is enforced by the workflow description: Phase 1 is exploration, Phase 2 is design. The agent cannot reach Phase 2 without completing Phase 1. Additionally, Phase 1 specifies that only the Explore subagent type can be used -- this prevents the agent from "exploring" by doing design work in disguise.

## Failure Mode Analysis

### What Goes Wrong Without This
An agent tasked with "add a user authentication feature" might immediately propose creating a custom authentication system, unaware that the codebase already has an auth library, a pattern for how sessions are managed, or a framework integration that makes custom auth unnecessary. Without forced exploration, design is based on the agent's general knowledge of authentication rather than the specific codebase's existing patterns. This produces:
1. Proposals that duplicate existing functionality
2. Designs inconsistent with the codebase's established patterns
3. Plans that will require significant rework when the agent encounters the existing code during implementation

### How Common Is This Failure
"Design before understanding" is one of Claude Code's three explicitly named theory-of-failure modes (premature action). The framework considers it common enough to enforce exploration as a mandatory phase gate, not just a best-practice recommendation.

### Model Specificity
LLMs have extensive training on "how to implement X" patterns. When asked to implement something, the natural response is to draw on that training -- which produces solutions based on common approaches rather than codebase-specific patterns. The forced exploration phase creates a mandatory anchoring step that prioritizes codebase-specific knowledge over trained defaults.

## Layering

### Layer Depth
First-order attention director for exploration before design. The "actively search for existing functions, utilities, and patterns that can be reused" instruction is also a failure-mode countermeasure against unnecessary new code creation (it explicitly prioritizes reuse over new implementation). The phase gate is structural: it creates a temporal separation between exploration and design that prevents the two from being conflated.

### Related Interceptions
- `claude-code--behavioral-guardrail--plan-mode-hard-lock` -- the overall read-only constraint that enforces the exploration-only nature of plan mode
- `claude-code--failure-mode-countermeasure--read-before-modify-requirement` -- the general read-before-modify pattern that applies outside plan mode

### Guards Pattern
Guards the plan quality by ensuring plans are grounded in actual codebase knowledge rather than generic LLM knowledge. Without this attention director, plans would frequently propose solutions that don't fit the existing codebase.

### Based On Assumption
Parallel Explore agents with specific search foci produce better exploration coverage than a single comprehensive exploration. The phase workflow assumes that the exploration coverage problem can be solved by spawning multiple agents with complementary search scopes.

## Effectiveness

### Evidence of Effectiveness
The calibrated scaling guidance (1 agent for isolated/known tasks, multiple agents for uncertain/multi-area tasks) shows the framework has made a cost-quality tradeoff for exploration depth. The explicit instruction to "avoid proposing new code when suitable implementations already exist" converts the exploration phase into a reuse-discovery phase, which has a concrete payoff (less implementation work, more consistent codebase).

### Potential Weaknesses
1. Parallel Explore agents may produce overlapping coverage rather than complementary coverage if the coordinator does not give them sufficiently differentiated search foci.
2. The phase gate is enforced by instructions, not by structural tools -- an agent could bypass Phase 1 by jumping directly to Phase 2 design if it believes it already understands the codebase well enough.
3. Exploration is bounded by what Explore agents can find with read-only tools. Dynamically generated code, runtime configuration, and environment-specific patterns may not be discoverable through static file exploration.

### Comparable Approaches
Spec-kit has a taxonomy-based coverage scan that forces multi-dimension analysis before specification. BMAD has a mandatory context-loading step before work begins. The Claude Code approach is distinctive in its use of parallel sub-agents for exploration (rather than a single read-more-files instruction) and in the explicit "reuse over new code" direction within the exploration phase.
