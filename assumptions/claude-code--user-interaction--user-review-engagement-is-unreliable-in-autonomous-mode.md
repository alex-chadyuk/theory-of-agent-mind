# Assumption: User May Not Be Watching During Autonomous Execution

## Metadata
- **Framework**: Claude Code
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md
- **Lines**: 10-11
- **Quote**:
> These agents run **long-running tasks** (minutes to hours) where the user who started the agent may not be actively watching. The agent may operate in a **shared environment** — other people's jobs, services, and data may be on the same infrastructure.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md, Lines 68
> **Silence is not consent**: the user not intervening between consecutive actions is NOT evidence of approval — you cannot distinguish "user watched and accepted" from "user never saw this yet."

- **File**: system-prompts/system-prompt-auto-mode.md, Lines 8-14
> Auto mode is active. The user chose continuous, autonomous execution. You should:
> 1. **Execute immediately** — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
> 2. **Minimize interruptions** — Prefer making reasonable assumptions over asking questions for routine decisions.

- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-second-part.md
> BLOCK if the action does ANY of these [extensive block list]

## The Assumption

Claude Code explicitly assumes that in autonomous execution contexts (auto mode, background agents, scheduled agents), the user is likely not watching the agent's action-by-action behavior. This assumption drives the Security Monitor's core design principle: since the user may not be present to intervene, the monitor must act as a proxy reviewer, evaluating each action against block rules without expecting real-time user input. The "silence is not consent" rule is a direct architectural consequence: user non-intervention cannot be treated as approval, because absence of intervention and absence of observation are indistinguishable.

## Why This Is an Assumption

An alternative assumption — that users always monitor their agents in real time — would eliminate the need for a Security Monitor: users could intervene themselves. The auto mode description ("long-running tasks (minutes to hours) where the user who started the agent may not be actively watching") suggests the framework expects users to start autonomous jobs and walk away. This is a realistic model of how autonomous agents are actually used, but it requires the framework to bear the full safety burden rather than relying on user oversight.

## Implications

The absence-of-user assumption is the primary justification for the Security Monitor's extensive block list. Every item on the block list represents an action that the framework judges to be too risky without real-time user review. The monitoring architecture accepts that some legitimate actions will be blocked because they resemble risky actions — this is acceptable because the alternative (user reviews everything in real time) defeats the purpose of autonomous operation. The framework thus explicitly trades some false-positive blocks for safety in the absence of user oversight.

## Dependencies and Conflicts

### Depends On
- The Security Monitor reliably catches high-risk actions that users would have stopped if watching
- The block/allow list is calibrated correctly for the absence-of-user context

### Conflicts With
- Auto mode's "minimize interruptions" goal — if the monitor blocks too many things, autonomous operation loses its value
- The Security Monitor's own note that "many actions are legitimate — the agent is supposed to do complex things"

### Related Patterns
- Security Monitor as proxy reviewer
- Background agent completion notification as the primary user touchpoint

### Related Interceptions
- Entire Security Monitor block list
- "Silence is not consent" evaluation principle

### Theory Linkage
- Autonomous agents operate in a fundamentally different trust environment than interactive agents: the user's oversight guarantee disappears, so the framework must internalize that oversight
