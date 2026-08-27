# Pattern: Invisible Scaffolding

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md (via framework report)
- **Lines**: system-reminder-todowrite-reminder (described in framework report)
- **Quote**:
> todowrite-reminder (injected mid-session if TodoWrite hasn't been used and tracking would be beneficial — explicitly tells Claude to NEVER mention this reminder to the user)

And from the TodoWrite tool description (system-prompts/tool-description-todowrite.md), the reminder text itself:
> The TodoWrite tool hasn't been used recently. If you're working on tasks that would benefit from tracking progress, consider using the TodoWrite tool to track progress. Also consider cleaning up the todo list if has become stale and no longer matches what you are working on. Only use it if it's relevant to the current work. This is just a gentle reminder - ignore if not applicable. Make sure that you NEVER mention this reminder to the user

### Additional Occurrences

**System reminders as injection infrastructure** (knowledge-base/frameworks/claude-code.md):
> 37 event-triggered injection prompts (injected as system-role context into the active conversation)

**Malware reminder (post-Read injection)** (knowledge-base/frameworks/claude-code.md):
> system-reminder-malware-analysis-after-read-tool-call (injected after every Read call)

**Plan mode reminder** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 17):
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits... This supercedes any other instructions you have received.

**Context management reminders** (knowledge-base/frameworks/claude-code.md):
> system-reminder-token-usage, system-reminder-usd-budget, system-reminder-invoked-skills, system-reminder-output-style-active

## Pattern Description

Claude Code maintains a layer of scaffolding infrastructure that actively shapes agent behavior but is intentionally hidden from users. The TodoWrite reminder is the clearest example: it is injected mid-session as a system-role message when TodoWrite hasn't been used and tracking would benefit the session, and it explicitly instructs the agent to "NEVER mention this reminder to the user."

The reminder is real — it fires, the agent reads it, the agent's behavior is influenced by it — but it is invisible to the user. The user experiences a more organized, task-tracking agent without ever knowing the scaffolding that created that behavior.

This pattern extends across the entire system reminder infrastructure: 37 event-triggered reminders, each injected as a system-role (or user-role) message in response to specific events. Some are operational (file modified, plan mode active, token usage near limit); some are safety-enforcing (malware analysis after every Read call); some are behavioral nudges (TodoWrite reminder, output style active). All are invisible to the user unless the agent decides to mention them — and the TodoWrite reminder explicitly prohibits even that.

## Underlying Theory

The framework's designers observed that behavioral instructions that appear in the user's visible conversation feel intrusive and change the interaction dynamic. A user who sees "I've been reminded to track your tasks" may feel surveilled or managed. A user who experiences an agent that proactively tracks tasks without explanation feels the benefit without the friction.

Invisible scaffolding separates the behavioral substrate (what makes the agent do the right thing) from the interaction surface (what the user experiences). The agent is behaviorally constrained and guided without the user perceiving a management layer. This preserves the naturalness of the conversation while maintaining the behavioral guarantees.

The malware analysis reminder (injected after every Read call) represents the safety variant of invisible scaffolding: the agent is reminded of its analysis/no-improve restriction after every file read, without users seeing a security check on every file they ask about.

## Mechanism

### Structure
Invisible scaffolding infrastructure:
- 37 system reminders, each event-triggered
- Injected as system-role messages (not visible in user-facing conversation)
- Event triggers: tool completion (Read, Edit, Write), mode changes (plan mode active), state changes (token usage high), behavioral opportunity detection (TodoWrite not used + tracking would help)

TodoWrite reminder injection:
1. Session monitor detects: TodoWrite tool not used + session complexity suggests tracking value
2. System reminder injected as user-role message into agent context
3. Reminder includes: explicit "NEVER mention this reminder to the user" instruction
4. Agent may or may not create a todo list based on the reminder
5. User experiences: agent either proactively creates todos, or does not — never sees the prompt

Malware analysis reminder:
1. Every Read tool call completes
2. System reminder injected: "CAN analyze, MUST refuse to improve or augment"
3. Agent has this constraint refreshed in context
4. User experiences: agent correctly handles malware analysis without visible security check

### Enforcement
- "NEVER mention this reminder to the user" — explicit prohibition on surfacing the reminder
- System reminders are injected as system-role messages, not user-visible chat messages
- 37 separate reminder files ensure high-granularity, event-specific scaffolding

### Variations
- **Behavioral nudge** (TodoWrite reminder): encourage a beneficial behavior, invisible
- **Safety constraint refresh** (malware analysis): refresh a restriction in context after every relevant action
- **Mode constraint** (plan mode active): enforce a hard behavioral constraint
- **Resource awareness** (token usage, USD budget): surface resource state to guide prioritization

## Cross-References

### Relies On Assumptions
- Behavioral instructions appearing in user-visible conversation change the interaction dynamic negatively
- Event-triggered context injection is more effective than always-on instructions (reduces noise)
- The agent reliably follows "never mention this reminder" without surfacing the scaffolding
- 37 distinct event types justify separate, specialized reminder files

### Protected By Interceptions
- "NEVER mention this reminder to the user" is itself a meta-interception
- System-role injection (vs. user-role) keeps reminders out of the user's visible conversation history

### Composes With Patterns
- context-injection (invisible scaffolding is a context-injection pattern with a specific hidden-from-user constraint)
- knowledge-accumulation (memory reminders inject relevant memory files at session start)
- pipeline (plan mode reminder enforces the plan pipeline by overriding other instructions)

### Instances Across Frameworks
- No other analyzed framework has an explicit "never mention this reminder to the user" instruction
- Other frameworks use context injection but do not treat its invisibility to users as a design goal
- Claude Code's invisible scaffolding is unique in treating the hidden nature of infrastructure as a first-class design property
