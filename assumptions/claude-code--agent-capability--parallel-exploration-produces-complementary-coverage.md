# Assumption: Parallel Exploration Agents Produce Complementary, Not Redundant, Coverage

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 30-35
- **Quote**:
> **Launch up to ${PLAN_V2_EXPLORE_AGENT_COUNT} ${EXPLORE_SUBAGENT.agentType} agents IN PARALLEL** (single message, multiple tool calls) to efficiently explore the codebase.
> - Use multiple agents when: the scope is uncertain, multiple areas of the codebase are involved, or you need to understand existing patterns before planning.
> - If using multiple agents: Provide each agent with a specific search focus or area to explore. Example: One agent searches for existing implementations, another explores related components, a third investigating testing patterns

### Supporting Evidence
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 44-58
> You can launch up to ${PLAN_V2_PLAN_AGENT_COUNT} agent(s) in parallel.
> - **Multiple agents**: Use up to ${PLAN_V2_PLAN_AGENT_COUNT} agents for complex tasks that benefit from different perspectives
> Example perspectives by task type:
> - New feature: simplicity vs performance vs maintainability
> - Bug fix: root cause vs workaround vs prevention
> - Refactoring: minimal change vs clean architecture

- **File**: system-prompts/agent-prompt-explore.md
> You are a file search specialist for Claude Code... NOTE: You are meant to be a fast agent that returns output as quickly as possible... Make efficient use of the tools that you have at your disposal

## The Assumption

The 5-phase plan mode assumes that when the coordinator launches multiple parallel Explore agents with different "search focuses," they will produce genuinely complementary coverage rather than overlapping or redundant results. Similarly, launching multiple Plan agents with different "perspectives" (e.g., "simplicity vs performance vs maintainability") assumes the resulting plans will represent meaningfully distinct approaches rather than converging on the same design. The model is that parallel agents, given different framings, explore different parts of the solution space.

## Why This Is an Assumption

The alternative is that LLM agents, when tasked with the same underlying problem from slightly different angles, will tend to converge on similar findings — a consequence of the model's training distribution producing similar priors regardless of framing. If this is true, parallel exploration produces duplicated work rather than complementary coverage, and parallel planning produces nearly identical plans regardless of the "perspective" label. There is no mechanism in the framework to detect or handle coverage overlap between parallel agents; the coordinator synthesizes their results, but this synthesis assumes the results are worth synthesizing.

## Implications

If the complementary-coverage assumption fails, the plan mode's Phase 1 and Phase 2 are doing redundant work that wastes tokens and latency without improving plan quality. The framework treats this as a quality optimization ("quality over quantity — try to use the minimum number of agents necessary") but does not provide a way to verify whether additional agents actually improved the exploration. The Explore agent's explicit note that it is "meant to be a fast agent" suggests speed is prioritized over depth, which may mean each parallel agent is doing shallow work that doesn't compound.

## Dependencies and Conflicts

### Depends On
- Coordinator correctly identifies distinct search focuses and perspectives for each parallel agent
- LLMs given different framings actually follow those framings rather than regressing to the mean
- Coordinator can meaningfully synthesize diverse perspectives after Phase 1/2

### Conflicts With
- The framework report's note that the "different perspectives" examples are quite similar in practice (e.g., "simplicity vs performance" often leads to the same architectural decisions)
- Sequential reasoning assumption: agents that share a training distribution may have deeply similar reasoning about software problems

### Related Patterns
- Phase-gated planning with parallel sub-phases
- "Quality over quantity" agent count guidance

### Related Interceptions
- Maximum agent count cap (PLAN_V2_EXPLORE_AGENT_COUNT) as a cost-control mechanism that implicitly acknowledges diminishing returns

### Theory Linkage
- Diversity of perspectives as a quality mechanism — assumes distinct framings produce distinct insights, analogous to ensemble methods in ML
