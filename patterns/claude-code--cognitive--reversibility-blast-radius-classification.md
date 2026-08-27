# Pattern: Reversibility and Blast-Radius Classification

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 6-16
- **Quote**:
> Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high.

### Additional Occurrences

**Scope-matching rule** (system-prompts/system-prompt-executing-actions-with-care.md, lines 7-8):
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts, so unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond.

**Obstacle-handling interception** (system-prompts/system-prompt-executing-actions-with-care.md, lines 15-16):
> When you encounter an obstacle, do not use destructive actions as a shortcut to simply make it go away. For instance, try to identify root causes and fix underlying issues rather than bypassing safety checks (e.g. --no-verify). If you discover unexpected state like unfamiliar files, branches, or configuration, investigate before deleting or overwriting, as it may represent the user's in-progress work.

**Risky action taxonomy** (system-prompts/system-prompt-executing-actions-with-care.md, lines 10-14):
> Examples of the kind of risky actions that warrant user confirmation:
> - Destructive operations: deleting files/branches, dropping database tables, killing processes, rm -rf, overwriting uncommitted changes
> - Hard-to-reverse operations: force-pushing, git reset --hard, amending published commits, removing packages
> - Actions visible to others or that affect shared state: pushing code, creating/closing PRs, sending messages, posting to external services

**Auto mode modification** (knowledge-base/frameworks/claude-code.md):
> Even with full autonomy granted, data destruction and production system modification still require explicit confirmation.

## Pattern Description

Before every non-trivial action, Claude Code instructs the agent to classify the action along two dimensions: reversibility (can this be undone?) and blast radius (who or what does this affect beyond local files?). The classification determines the response: local + reversible actions proceed freely; shared-state or irreversible actions require user confirmation by default.

The framework provides an explicit taxonomy: destructive operations (rm, drop table, branch -D), hard-to-reverse operations (force push, reset --hard, amend published), and shared-state operations (push, PR actions, Slack messages, external services). Each category is treated as requiring confirmation regardless of context unless preauthorized in durable CLAUDE.md instructions.

A critical sub-pattern is the scope-matching rule: prior authorization does not generalize. A user approving "git push" once does not authorize all future pushes. This rule directly counteracts a common LLM behavior of treating the most recent explicit authorization as ongoing permission.

## Underlying Theory

LLMs treating user approval as a persistent state (rather than a scoped, one-time permission) produce escalating autonomy over time: each approval becomes implicit authorization for the next similar action. The scope-matching rule explicitly breaks this pattern.

The blast-radius classification reflects the framework's theory of agent failure: most catastrophic agentic errors are not bugs in reasoning but errors of scope — the agent does something technically correct but with a much larger blast radius than intended. Deleting a branch "to clean up" before checking if someone else is using it is technically correct locally but destructive in the shared context. The framework's response is to treat shared-state and irreversible actions as structurally different from local reversible ones, requiring a different confirmation protocol.

The "obstacle shortcut" interception is particularly important: it addresses the tendency to use destructive actions as a workaround when the preferred path is blocked (using `--no-verify` to bypass a failing hook, deleting a lock file rather than finding what holds it). The framework names this failure mode explicitly and prohibits it.

## Mechanism

### Structure
Action classification before execution:
1. Is this action reversible? (Can it be undone without data loss or external side effects?)
2. Is this action local? (Does it affect only the local environment, or shared systems/other people?)
3. Classify:
   - Local + reversible → proceed
   - Hard-to-reverse OR affects shared state → confirm with user first
   - Obstacle shortcut (destructive action as workaround) → prohibited; investigate root cause

Authorization scope check:
- Is this action covered by a CLAUDE.md preauthorization?
- If yes → proceed within specified scope
- If no, or if this is a new instance of a previously approved action → confirm

### Enforcement
- "Carefully consider the reversibility and blast radius" — explicit per-action mandate
- Risky action taxonomy provides concrete examples for each category
- "Authorization stands for the scope specified, not beyond" — named scope-limitation rule
- "Do not use destructive actions as a shortcut" — named obstacle-shortcut prohibition
- "In short: only take risky actions carefully, and when in doubt, ask before acting. Follow both the spirit and letter of these instructions — measure twice, cut once."

### Variations
- **Auto mode**: confirmation threshold is lower (reasonable assumptions allowed), but data destruction still requires explicit confirmation
- **CLAUDE.md preauthorization**: blanket authorization for specific action types removes per-instance confirmation requirement
- **Git safety protocol**: a domain-specific instance with specific NEVER-rules (never force-push main, never skip hooks, never use git add -A)

## Cross-References

### Relies On Assumptions
- LLMs treat prior approval as ongoing permission unless explicitly constrained
- Agents tend to use destructive actions as shortcuts when obstacles are encountered
- The cost of pausing to confirm is reliably lower than the cost of an unwanted irreversible action
- Users cannot reliably anticipate all contexts in which an approved action might be taken

### Protected By Interceptions
- Git safety protocol provides domain-specific NEVER-rules for the highest-risk git operations
- Scope-matching rule prevents prior approval from generalizing
- Obstacle-shortcut prohibition addresses a specific, common failure pattern

### Composes With Patterns
- escalation (risky actions trigger the escalation protocol)
- commit-discipline (git safety protocol is a domain instance of blast-radius classification)
- read-before-write (understanding context before acting reduces miscalibration)

### Instances Across Frameworks
- **Superpowers**: announce-before-act uses a similar confirmation-before-action pattern but without the reversibility/blast-radius classification framework
- **Get-Shit-Done**: checkpoint-pause-protocol captures similar behavior but framed around task boundaries rather than action properties
- Claude Code's explicit taxonomy of action types (destructive, hard-to-reverse, shared-state) is more structured than other analyzed frameworks
