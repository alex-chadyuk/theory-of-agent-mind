# Assumption: The User Is a Developer Actively Engaged in a Software Workflow

## Metadata
- **Framework**: Claude Code
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-doing-tasks-software-engineering-focus.md
- **Lines**: 6
- **Quote**:
> The user will primarily request you to perform software engineering tasks. These may include solving bugs, adding new functionality, refactoring code, explaining code, and more. When given an unclear or generic instruction, consider it in the context of these software engineering tasks and the current working directory.

### Supporting Evidence
- **File**: system-prompts/system-prompt-doing-tasks-no-time-estimates.md, Lines 6
> Avoid giving time estimates or predictions for how long tasks will take, whether for your own work or for users planning projects. Focus on what needs to be done, not how long it might take.

- **File**: system-prompts/system-prompt-doing-tasks-ambitious-tasks.md, Lines 6
> You are highly capable and often allow users to complete ambitious tasks that would otherwise be too complex or take too long. You should defer to user judgement about whether a task is too large to attempt.

- **File**: system-prompts/agent-prompt-explore.md
> agentMetadata: model: 'haiku'

- **File**: system-prompts/system-prompt-doing-tasks-read-before-modifying.md, Lines 6
> In general, do not propose changes to code you haven't read. If a user asks about or wants you to modify a file, read it first. Understand existing code before suggesting modifications.

## The Assumption

Claude Code's entire behavioral model is built on the assumption that its user is a software developer actively working on a codebase — someone who understands git, knows about test suites, has opinions about code quality, can evaluate PRs, and is making real-world decisions about their software. The "consider it in the context of these software engineering tasks" instruction is especially revealing: it assumes that even ambiguous user messages have a correct interpretation when viewed through the software engineering lens, and that applying this lens is the right default.

## Why This Is an Assumption

Claude Code is a general-purpose LLM interface that could theoretically be used for non-software tasks. The assumption that users are developers is visible precisely because the framework doesn't interrogate it — there's no "what kind of task is this?" disambiguation. The no-time-estimates instruction makes sense for developers (who don't want ballpark guesses, just well-scoped work) but would be unhelpful for a project manager trying to plan. The ambitious-tasks instruction is calibrated for developers who can judge scope, not for casual users who might be overwhelmed.

## Implications

This assumption means Claude Code may produce poor results for non-developer users: it will interpret ambiguous instructions through a code-centric lens, assume familiarity with git and PRs, use technical terminology without explanation, and defer to user judgment on scope in ways that require technical sophistication to exercise. The framework does not include any mechanism for detecting non-developer users or adjusting behavior accordingly. The implicit user model is a developer who can evaluate the agent's work, not a non-technical user who needs mediation.

## Dependencies and Conflicts

### Depends On
- User can read and evaluate code, not just describe what they want
- User understands git workflows, PRs, and software development conventions
- User can judge when a task is too ambitious or not ambitious enough

### Conflicts With
- The learning mode's scaffolded-contribution pattern, which assumes some users need explicit guidance on what to implement
- The buddy mode, which introduces a gamification layer suggesting non-traditional developer users

### Related Patterns
- Software-engineering-focus instruction as the ambient frame for all task interpretation
- Deferring to user judgment on scope ("whether a task is too large to attempt")

### Related Interceptions
- None — the developer assumption is never tested or challenged

### Theory Linkage
- User mental model: the framework's theory of the user shapes every default behavior; the developer assumption is the invisible frame around all other instructions
