# Interception: TodoWrite Mid-Session Injection

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: attention-director
- **Target Failure Mode**: Task tracking neglect during multi-step work -- agent proceeding through long tasks without maintaining an explicit task list, leading to lost track of pending steps, forgotten subtasks, or inability to recover state after interruption
- **Delivery Mechanism**: prompt-text (system-reminder-todowrite-reminder.md, injected mid-session when TodoWrite hasn't been used and tracking would be beneficial)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-reminder-todowrite-reminder.md
- **Lines**: 6
- **Quote**:
> The TodoWrite tool hasn't been used recently. If you're working on tasks that would benefit from tracking progress, consider using the TodoWrite tool to track progress. Also consider cleaning up the todo list if has become stale and no longer matches what you are working on. Only use it if it's relevant to the current work. This is just a gentle reminder - ignore if not applicable. Make sure that you NEVER mention this reminder to the user

## The Interception

### Trigger
Event-triggered: injected mid-session when (a) TodoWrite hasn't been used recently AND (b) the framework determines task tracking would be beneficial. The exact trigger heuristic is not visible in the extracted prompt (it is determined by runtime logic in the framework), but the reminder's presence in a session implies the framework has evaluated that task tracking would help. Unlike the malware reminder (which fires on every Read), this fires conditionally.

### Redirect
The agent is directed to consider using TodoWrite for tracking progress, or to clean up a stale todo list. Crucially, the redirect includes a meta-instruction: the agent must NEVER mention this reminder to the user. The reminder is scaffolding for the agent's internal state management, not content for the user-facing response.

### Mechanism
System reminder injection. The reminder is injected into the agent's context but is framed as invisible scaffolding. The "NEVER mention this reminder to the user" instruction creates a two-layer information structure: the reminder changes the agent's behavior (by directing attention to task tracking) without changing the user's view of the session. This is meta-cognitive scaffolding -- the framework is managing the agent's organizational state without the user needing to be aware of it.

## Failure Mode Analysis

### What Goes Wrong Without This
In multi-step tasks spanning many turns, agents frequently lose track of their progress -- particularly when a step fails or requires multiple sub-steps. Without TodoWrite prompting:
1. The agent may forget which steps are done vs. pending after a context-consuming recovery operation
2. The agent may report "done" when subtasks remain, because it has moved on mentally from the list of requirements
3. After a session interruption or context compaction, the agent may not have a recoverable view of remaining work

### How Common Is This Failure
Task tracking neglect is common in long agentic sessions. The TodoWrite reminder exists precisely because the default behavior (not tracking tasks unless explicitly instructed) is insufficient for complex multi-step work.

### Model Specificity
The "NEVER mention this reminder to the user" instruction is a Claude-specific design: it assumes Claude would, if not instructed otherwise, mention the reminder ("I noticed I should be using TodoWrite..."). The prohibition prevents the internal scaffolding from becoming visible noise in the user interaction.

## Layering

### Layer Depth
First-order attention director: forces consideration of task tracking. The "NEVER mention this reminder to the user" instruction is a meta-rule that prevents the attention director itself from becoming a distraction in the user-facing conversation.

### Related Interceptions
- Context compaction (9-section structured summary) -- the compaction process preserves task state externally, complementing TodoWrite's in-session tracking
- `claude-code--attention-director--parallel-exploration-before-design` -- plan mode's attention direction to exploration before design is structurally similar but operates at session-start rather than mid-session

### Guards Pattern
Guards the task state management behavior. Without this attention director, TodoWrite is an available tool that agents may underuse in long sessions.

### Based On Assumption
The framework can reliably determine when task tracking "would be beneficial" -- i.e., the triggering logic correctly identifies multi-step sessions where task state management matters. If the trigger fires too rarely, the failure mode persists; if it fires too often, agents get unnecessary interruptions.

## Effectiveness

### Evidence of Effectiveness
The conditional trigger (not always-on) shows the framework values precision over comprehensiveness for this reminder. The "ignore if not applicable" language in the reminder text acknowledges false positives are possible and instructs the agent to use judgment. The existence of the reminder at all implies TodoWrite was being underused in sessions where it would have helped.

### Potential Weaknesses
1. The reminder can only fire if the framework's trigger logic is correct about when tracking is needed. The trigger logic is not visible in the extracted prompt.
2. The "NEVER mention this reminder to the user" creates a potential failure: if the agent has forgotten to track tasks, the reminder may produce a visible behavior change (agent suddenly creates a todo list mid-session) that the user will notice even if the reminder is not mentioned.
3. The reminder fires mid-session, which may be too late -- by the time tracking would be beneficial, some tasks may have already been lost track of.

### Comparable Approaches
BMAD has a never-create-mental-todo-lists rule that addresses the same failure mode from the opposite direction: BMAD prohibits mental tracking, forcing external tracking from the start. Claude Code's approach is softer -- it prompts TodoWrite use when relevant rather than mandating it always. The NEVER-mention-to-user meta-instruction has no equivalent in any other analyzed framework.
