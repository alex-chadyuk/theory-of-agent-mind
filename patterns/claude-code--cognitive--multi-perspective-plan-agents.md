# Pattern: Multi-Perspective Plan Agents

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: perspective-taking
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 39-57
- **Quote**:
> Launch Plan agent(s) to design the implementation based on the user's intent and your exploration results from Phase 1.
>
> **Multiple agents**: Use up to N agents for complex tasks that benefit from different perspectives
>
> Examples of when to use multiple agents:
> - The task touches multiple parts of the codebase
> - It's a large refactor or architectural change
> - There are many edge cases to consider
> - You'd benefit from exploring different approaches
>
> Example perspectives by task type:
> - New feature: simplicity vs performance vs maintainability
> - Bug fix: root cause vs workaround vs prevention
> - Refactoring: minimal change vs clean architecture

### Additional Occurrences

**Plan agent prompt** (system-prompts/agent-prompt-plan-mode-enhanced.md, lines 40-44):
> You will be provided with a set of requirements and optionally a perspective on how to approach the design process.

**Parallel Plan agents** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 39):
> You can launch up to N agent(s) in parallel.

## Pattern Description

For complex planning tasks, Claude Code spawns multiple Plan agents in parallel, each with a different explicitly-assigned perspective. Rather than a single agent trying to consider all trade-offs, perspectives are separated into independent planning processes. Typical triplets include simplicity vs. performance vs. maintainability (new features) or root-cause vs. workaround vs. prevention (bug fixes). Each agent produces an independent plan; the coordinator synthesizes in Phase 3.

The Explore phase is similarly parallelized: different agents receive different search focuses (one agent searches for existing implementations, another explores related components, a third investigates testing patterns). The result is a structured exploration of the solution space rather than a single agent's traversal.

## Underlying Theory

A single planning agent tends to commit to the first coherent approach it generates. Once the agent has a plan, subsequent reasoning anchors on that plan — alternatives are evaluated against it rather than generated independently. Parallel perspective-taking works around this by generating multiple plans in parallel without shared context, making anchoring impossible within the planning phase.

The theory also addresses a known LLM weakness: when asked to "consider trade-offs," an agent typically generates one approach and then lists several notional trade-offs without genuinely exploring alternatives. By assigning different perspectives to different agents and requiring each agent to design from that perspective, the framework forces genuine alternative generation rather than notional alternative listing.

## Mechanism

### Structure
Phase 2 (Design) multi-perspective structure:
1. Determine if task is complex enough for multiple Plan agents
2. Assign distinct perspectives (e.g., "simplicity," "performance," "maintainability")
3. Spawn all Plan agents in parallel (single message, multiple tool calls)
4. Each agent receives: Phase 1 exploration results + its specific perspective + requirements
5. Coordinator reads all plans in Phase 3 and synthesizes
6. AskUserQuestion for any remaining ambiguity before finalizing

Phase 1 (Explore) parallel structure:
1. Each Explore agent receives a specific search focus
2. All launched in parallel in a single message
3. Coordinator synthesizes before writing the plan

### Enforcement
- "Launch up to N agents in parallel" (single message mandate)
- Minimum: "Launch at least 1 Plan agent for most tasks — it helps validate your understanding"
- Skip condition: "Only for truly trivial tasks (typo fixes, single-line changes, simple renames)"
- Agent system prompt: "You will be provided with... optionally a perspective" — perspective injection is structural
- Plan agents are read-only (cannot edit), ensuring independence

### Variations
- **Single Plan agent**: default for most tasks; still provides independent validation
- **Multi-perspective Plan agents**: for complex tasks; N agents with explicitly different perspectives
- **Parallel Explore agents**: different search focuses, not different analytical perspectives
- The Simplify skill's three parallel review agents (reuse, quality, efficiency) is a post-implementation variant of this pattern

## Cross-References

### Relies On Assumptions
- Single planning agents anchor on their first coherent approach
- Parallel generation with different perspectives produces genuinely different plans
- Synthesizing N independent plans produces better outcomes than a single agent listing N trade-offs
- Plan agents assigned "simplicity" and "performance" will genuinely approach the problem differently, not converge

### Protected By Interceptions
- Plan mode tool restrictions (read-only) prevent any Plan agent from partially implementing its plan
- Parallel launch in a single message prevents sequential anchoring between Plan agents

### Composes With Patterns
- fan-out/fan-in (Plan agents are a fan-out/fan-in instance within the planning phase)
- phase-gated-decomposition (multi-perspective planning is Phase 2; synthesis is Phase 3)
- never-delegate-understanding (coordinator must synthesize Phase 2 results in Phase 3 before implementation)

### Instances Across Frameworks
- **BMAD**: perspective-taking-roundtable uses separate personas but within a single agent context
- **Get-Shit-Done**: fan-out-fan-in-research uses parallel research agents but not parallel planning with distinct design perspectives
- Claude Code's assignment of explicit named perspectives to independent agents is structurally unique
