# Assumption: A Separate Planning Phase Produces Better Implementations Than Immediate Action

## Metadata
- **Framework**: Claude Code
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 17
- **Quote**:
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits (with the exception of the plan file mentioned below), run any non-readonly tools (including changing configs or making commits), or otherwise make any changes to the system. This supercedes any other instructions you have received.

### Supporting Evidence
- **File**: system-prompts/system-prompt-auto-mode.md, Lines 11
> 3. **Prefer action over planning** — Do not enter plan mode unless the user explicitly asks. When in doubt, start coding.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 25-27
> Phase 1: Initial Understanding
> Goal: Gain a comprehensive understanding of the user's request by reading through code and asking them questions. Critical: In this phase you should only use the ${EXPLORE_SUBAGENT.agentType} subagent type.
> Focus on understanding the user's request and the code associated with their request. Actively search for existing functions, utilities, and patterns that can be reused — avoid proposing new code when suitable implementations already exist.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 37-57
> Phase 2: Design
> Goal: Design an implementation approach.
> Launch ${PLAN_SUBAGENT.agentType} agent(s) to design the implementation based on the user's intent and your exploration results from Phase 1.

## The Assumption

Plan mode embeds the assumption that a dedicated read-only planning phase — before any code is written — produces better implementations than diving straight into coding. The 5-phase structure (understand, explore, design, review, present) represents a specific theory of how good software plans are made. The auto mode's inverse instruction ("prefer action over planning") reveals that this is indeed an assumption: the framework holds both the plan-first and action-first theories simultaneously, treating them as appropriate for different contexts.

## Why This Is an Assumption

Auto mode explicitly rejects plan-first as the default ("when in doubt, start coding"), showing the framework designers themselves are uncertain which is better for all cases. A pure action-first theory would eliminate plan mode entirely; a pure plan-first theory would make plan mode the universal default. Claude Code offers both, mediated by user choice. The underlying assumption in plan mode is that the cost of planning (time, agent calls, plan file overhead) produces a net-positive return in implementation quality, particularly for complex tasks.

## Implications

Plan mode's mandatory lock-out of all edit tools means the agent cannot make even "obvious" fixes it discovers during exploration — it must record them in the plan file instead. This is a strict consequence of the plan-quality assumption: premature action, even if correct, undermines the plan's value as the single source of truth for what will be implemented. The "supercedes any other instructions" override ensures that no prior authorization (e.g., from auto mode) can bypass the read-only constraint during planning.

## Dependencies and Conflicts

### Depends On
- Users can correctly judge when a task benefits from upfront planning vs. immediate action
- The 5-phase structure is well-calibrated for the planning tasks users actually have
- Plan quality can be evaluated before implementation begins

### Conflicts With
- Auto mode's explicit instruction to "prefer action over planning"
- The framework's own admission that plan agents skipping trivial tasks ("truly trivial tasks (typo fixes, single-line changes)") are appropriate

### Related Patterns
- 5-phase plan mode orchestration
- Parallel Explore agents in Phase 1, parallel Plan agents in Phase 2

### Related Interceptions
- Plan mode "supercedes any other instructions" — the strongest override in the framework
- ExitPlanMode as the only valid approval mechanism (prevents text-question workarounds)

### Theory Linkage
- "Measure twice, cut once" design philosophy: planning is investing time to reduce implementation errors
- The plan/act separation maps onto the classic software development distinction between design and implementation phases
