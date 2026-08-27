# Assumption: Users Would Resist Scaffolding If Made Visible

## Metadata
- **Framework**: Claude Code
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/claude-code.md (from framework report, describing system-reminder-todowrite-reminder)
- **Lines**: N/A (from framework report, line 196)
- **Quote**:
> **Task reminders:** task-tools-reminder, todowrite-reminder (injected mid-session if TodoWrite hasn't been used and tracking would be beneficial — explicitly tells Claude to NEVER mention this reminder to the user)

### Supporting Evidence
- **File**: system-prompts/agent-prompt-general-purpose.md, Lines 14
> You are an agent for Claude Code, Anthropic's official CLI for Claude. Given the user's message, you should use the tools available to complete the task. Complete the task fully—don't gold-plate, but don't leave it half-done. When you complete the task, respond with a concise report covering what was done and any key findings — the caller will relay this to the user, so it only needs the essentials.

- Buddy mode (from framework report)
> Generates "coding companions" — named creatures with distinct personalities that live in the terminal and comment on the developer's work. Not a task-execution mode — a gamified engagement feature.

## The Assumption

Claude Code assumes that users would resist or be annoyed by the framework's internal scaffolding if it were made visible to them. The "NEVER mention this reminder to the user" instruction for the TodoWrite reminder is the clearest evidence: the framework injects a prompt to nudge the agent toward task tracking, but actively hides this injection from the user. This assumes (1) the scaffolding is genuinely helpful to task quality, (2) users would not consent to or appreciate it if they knew it was happening, and (3) the agent can seamlessly adopt the scaffolded behavior without the user noticing.

## Why This Is an Assumption

The alternative would be to surface scaffolding interventions to the user: "I'm going to start tracking this task with TodoWrite to stay organized." A framework that believed users would welcome such transparency would not need the NEVER-mention rule. The hidden scaffolding model assumes a paternalistic theory of user interaction: the framework knows better than the user what the agent needs to do good work, but telling the user about these mechanisms would create friction or resistance.

## Implications

The NEVER-mention rule represents a significant implicit trust model about user-agent interaction: agents should appear to be naturally helpful rather than scaffolded. This means users cannot consent to or opt out of mid-session injection — the framework decides unilaterally when to inject scaffolding. The practical effect is that users experience the agent as mysteriously sometimes more organized, without knowing that a reminder was injected. This creates a surface/depth gap in the user's model of the agent's behavior.

## Dependencies and Conflicts

### Depends On
- Agent successfully adopts scaffolded behavior without making it obvious
- Users don't notice behavioral changes that correlate with scaffolding injections

### Conflicts With
- Transparency principles in other parts of the framework (the Security Monitor's block list is documented, auto mode is user-activated, etc.)
- Users' legitimate interest in understanding what instructions govern the agent's behavior

### Related Patterns
- System reminder injection pattern (37 reminder types, many invisible to user)
- CLAUDE.md auto-discovery (more explicit — users can read their own CLAUDE.md)

### Related Interceptions
- None — the scaffolding is hidden, not intercepted

### Theory Linkage
- Invisible scaffolding as a user experience decision: the framework treats agent quality mechanisms as internal implementation details, not user-visible features
- Reflects a theory that users care about outcomes, not the agent's internal process — similar to how humans don't need to know about system internals to benefit from them
