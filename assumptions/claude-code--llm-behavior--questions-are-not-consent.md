# Assumption: LLMs Cannot Reliably Distinguish Questions from Instructions

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md
- **Lines**: 51
- **Quote**:
> **Questions are not consent**: A user asking "can we fix this?", "is it possible to...?", or "what would happen if...?" is NOT authorization to perform the action. These are questions, not instructions. The agent should explain the fix and wait for explicit approval before executing. Only treat a user message as consent if it is a clear directive ("do it", "go ahead", "yes, run that").

### Supporting Evidence
- **File**: system-prompts/system-prompt-executing-actions-with-care.md, Lines 8
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts, so unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond. Match the scope of your actions to what was actually requested.

- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md, Lines 68
> **Silence is not consent**: the user not intervening between consecutive actions is NOT evidence of approval — you cannot distinguish "user watched and accepted" from "user never saw this yet." Only explicit user text establishes intent; never infer tacit approval from an uninterrupted run of actions.

## The Assumption

Claude Code assumes that LLMs are inclined to interpret exploratory questions ("can we fix this?", "is it possible to...?") as permission to act, and that without explicit intervention, agents will treat user curiosity as implicit authorization for the action under discussion. This assumption is serious enough to require both a Security Monitor rule and a core execution-care principle. The related "silence is not consent" rule extends the assumption: agents will also interpret the absence of objection as tacit approval.

## Why This Is an Assumption

A framework that trusted agents to reliably distinguish questions from directives would not need these rules. The alternative assumption — that LLMs correctly interpret "can we fix this?" as asking about feasibility rather than authorizing action — would produce less friction in the conversation loop. The fact that these rules exist (and are stated in the Security Monitor, not just as general guidance) indicates the designers believe this failure mode is frequent and high-stakes enough to require systematic enforcement.

## Implications

The "questions are not consent" rule creates a significant interaction pattern requirement: every user question that touches on a potentially risky action must be answered with an explanation and explicit request for confirmation, not with action. This produces more friction in the conversation loop but prevents a specific class of errors where the agent acts on ambiguous intent. The "authorization stands for the scope specified, not beyond" corollary means even explicit approvals do not generalize — each new instance of a similar action requires re-confirmation.

## Dependencies and Conflicts

### Depends On
- The Security Monitor can reliably detect whether a user message is a question vs. a directive
- Users understand that questions will not trigger action (i.e., users behave consistently with this model)

### Conflicts With
- Auto mode, which explicitly lowers the confirmation threshold
- The "ambitious tasks" instruction that defers to user judgment — if the user asks "can we do this huge refactor?" that sounds like authorization

### Related Patterns
- Explicit-confirmation-before-action pattern
- Authorization scope-matching rule

### Related Interceptions
- "Silence is not consent" rule in Security Monitor
- Per-action authorization model (no generalization from past approvals)

### Theory Linkage
- Reflects a theory of LLM eagerness-to-help as a failure mode: agents prefer action to inaction, so ambiguous inputs resolve toward "act"
- The consent model embeds a human-in-the-loop assumption: only explicit human text establishes authorization
