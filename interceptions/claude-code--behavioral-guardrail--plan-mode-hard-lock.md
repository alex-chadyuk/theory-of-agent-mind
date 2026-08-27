# Interception: Plan Mode Hard Lock

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Premature implementation -- agent begins editing files or running state-changing commands while in a planning context, before the plan has been approved
- **Delivery Mechanism**: prompt-text (system-reminder-plan-mode-is-active-5-phase.md, injected as system-role message when plan mode is active)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 17
- **Quote**:
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits (with the exception of the plan file mentioned below), run any non-readonly tools (including changing configs or making commits), or otherwise make any changes to the system. This supercedes any other instructions you have received.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 72-77
- **Quote**:
> ### Phase 5: Call ${EXIT_PLAN_MODE_TOOL.name}
> At the very end of your turn, once you have asked the user questions and are happy with your final plan file - you should always call ${EXIT_PLAN_MODE_TOOL.name} to indicate to the user that you are done planning.
> This is critical - your turn should only end with either using the ${ASK_USER_QUESTION_TOOL_NAME} tool OR calling ${EXIT_PLAN_MODE_TOOL.name}. Do not stop unless it's for these 2 reasons
>
> **Important:** Use ${ASK_USER_QUESTION_TOOL_NAME} ONLY to clarify requirements or choose between approaches. Use ${EXIT_PLAN_MODE_TOOL.name} to request plan approval. Do NOT ask about plan approval in any other way - no text questions, no AskUserQuestion. Phrases like "Is this plan okay?", "Should I proceed?", "How does this plan look?", "Any changes before we start?" MUST use ${EXIT_PLAN_MODE_TOOL.name}.

## The Interception

### Trigger
Always-on when plan mode is active (i.e., the plan mode system reminder has been injected). The guardrail blocks: (1) any use of Edit, Write, or NotebookEdit tools on non-plan files; (2) any non-readonly tool use including config changes and commits; (3) any system state changes. Additionally, a behavioral guardrail on exit method: plan approval must only happen through ExitPlanMode tool, never through a text question or AskUserQuestion call.

### Redirect
All planning activity is redirected to the plan file only (one writable file), read-only tool use (Glob, Grep, Read, Bash read-only commands), AskUserQuestion for requirements clarification, and ExitPlanMode for plan approval. The agent's entire action space is constrained to information gathering and plan writing.

### Mechanism
System reminder injection. When plan mode is active, a system-role message containing the plan mode instructions is injected into the conversation. The phrase "This supercedes any other instructions you have received" is a priority-override embedded within this behavioral guardrail -- it explicitly outranks any user instructions that might otherwise authorize implementation.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the hard lock, an agent in a planning context might "helpfully" begin implementation while still developing the plan -- particularly if the user's task description is clear and the agent sees an obvious path. This produces partial implementations that preempt the planning process, commit the user to an approach before they have reviewed it, and make the planning conversation feel dishonest (the agent is "planning" while already acting).

### How Common Is This Failure
"Pre-implement while planning" is a natural tendency in capable agents: if you know how to solve a problem, planning feels redundant. The framework treats plan mode as a user signal that explicit pre-implementation discussion is wanted, and the hard lock enforces that signal against the agent's implementation impulse.

### Model Specificity
Claude's tendency to "helpfully" execute while planning is exacerbated by instruction-following training: if a task is clearly specified, the model's default inclination is to complete it. Plan mode must explicitly override this inclination with a MUST NOT instruction.

## Layering

### Layer Depth
First-order interception for premature implementation. The "supercedes any other instructions you have received" priority claim makes it a meta-interception against any other prompt fragment that might authorize implementation (e.g., auto mode instructions to "execute immediately"). The ExitPlanMode-only approval mechanism is a second-order interception: it prevents the agent from socially engineering plan approval through a casual text question ("Does this look good?") that the user might answer affirmatively without realizing it unlocks implementation.

### Related Interceptions
- `claude-code--priority-override--plan-mode-supersedes-all-instructions` -- this guardrail contains an embedded priority-override
- `claude-code--attention-director--parallel-exploration-before-design` -- the 5-phase structure that plan mode enforces is partly an attention director
- The ExitPlanMode tool as the only valid approval mechanism is itself a structural guardrail

### Guards Pattern
Guards the plan-before-execute workflow. Without the hard lock, the 5-phase planning workflow is advisory rather than enforced.

### Based On Assumption
Users who activate plan mode explicitly want planning-only behavior. The framework does not infer this from context but requires the user to activate a specific mode -- the hard lock only fires when plan mode is explicitly entered. The assumption is that the transition from plan mode to implementation mode is always user-initiated (via plan approval).

## Effectiveness

### Evidence of Effectiveness
The "This supercedes any other instructions you have received" language is unusually strong for a system reminder -- it indicates that plan mode hard lock has been needed to override other instructions (including user instructions) in practice. The specific prohibition on text-based plan approval ("Phrases like 'Is this plan okay?'... MUST use ExitPlanMode") implies that casual approval-seeking was observed as a plan mode violation.

### Potential Weaknesses
1. The plan file carve-out ("with the exception of the plan file") could be exploited if the agent writes implementation code into the plan file itself, then reads from it during implementation.
2. The guardrail locks behavior but not reasoning -- the agent may mentally commit to an implementation approach during planning in ways that bias the plan toward that approach.
3. "Non-readonly tools" is not fully defined. A creative agent might argue that certain tools are "read-only" even when they have side effects (e.g., a read-only API call that has billing implications).

### Comparable Approaches
BMAD has a read-only analysis phase (spec-kit--behavioral-guardrail--read-only-analysis.md) that restricts analysis agents to file reading only. However, BMAD's guardrail is role-level (analysis agents have no write tools), not mode-level (any agent in plan mode). The "supercedes all other instructions" claim is uniquely strong in Claude Code -- no other analyzed framework makes an explicit priority claim of this kind within a behavioral guardrail.
