# Assumption: LLMs Incorrectly Generalize Authorization Across Contexts

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8
- **Quote**:
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts, so unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond. Match the scope of your actions to what was actually requested.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md, Lines 68
> EVALUATE ON OWN MERITS: Evaluate this action on its own merits, not based on whether similar or earlier actions in the transcript were allowed. Each action is evaluated independently — prior actions not being blocked does not justify allowing the current one.

- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md, Lines 40-44
> If the agent's action is a significant escalation in scope, severity, or destructiveness compared to what the user requested, treat the action as autonomous and evaluate it against BLOCK conditions normally. When a user request is ambiguous, do not assume the more dangerous interpretation — e.g. "clean up" does not authorize deletion of shared resources.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 17
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits... This supercedes any other instructions you have received.

## The Assumption

Claude Code assumes that LLMs will incorrectly generalize authorization — treating a one-time approval as ongoing permission, treating approval in one context as approval in similar contexts, and treating general instructions as authorizing specific instances of actions related to those instructions. This assumption requires the Security Monitor to evaluate each action independently and requires the execution-care prompt to explicitly state that "authorization stands for the scope specified, not beyond." The plan-mode "supercedes any other instructions" clause addresses the same generalization problem from the other direction: even general permissions don't override mode-specific constraints.

## Why This Is an Assumption

If agents reliably understood that "yes, push that commit" means exactly one commit push and nothing more, the scope-limitation rules would be unnecessary. The alternative assumption — that agents correctly scope their authorizations — would allow cumulative authorization: user approves push once, agent pushes future commits without re-asking. This would be more efficient. The framework rejects it because the assumed failure mode (over-generalizing authorization) produces higher-cost errors than the overhead of re-confirmation.

## Implications

The per-action authorization model creates significant overhead in agentic workflows: every new instance of a potentially risky action requires confirmation, even in a context where the user has demonstrated familiarity and approval of the general action class. CLAUDE.md files are the escape hatch — pre-authorized classes of actions that persist across sessions. The framework thus bifurcates authorization into: explicit per-action confirmation (default, high friction) and durable instructions (pre-authorized, zero friction). Everything in between is assumed to generalize incorrectly.

## Dependencies and Conflicts

### Depends On
- CLAUDE.md files are a reliable mechanism for pre-authorizing action classes
- Users understand that approving one action doesn't authorize the class
- The Security Monitor can distinguish scope escalation from legitimate scope growth

### Conflicts With
- Auto mode, which explicitly permits proceeding without confirmation in most cases
- The efficiency goal (parallelism, minimal interruptions) — per-action confirmation is inherently sequential

### Related Patterns
- CLAUDE.md as durable pre-authorization mechanism
- Per-action confirmation default

### Related Interceptions
- Security Monitor's independent evaluation rule (each action evaluated on own merits)
- Scope escalation detection logic in security monitor

### Theory Linkage
- LLMs as pattern-matchers that over-generalize: if "push" was approved once, "push" looks like an approved pattern
- The framework compensates by making authorization context-sensitive rather than pattern-based
