# Pattern: Git Safety Protocol

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md
- **Lines**: 18-26
- **Quote**:
> Git Safety Protocol:
> - NEVER update the git config
> - NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions.
> - NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
> - NEVER run force push to main/master, warn the user if they request it
> - CRITICAL: Always create NEW commits rather than amending, unless the user explicitly requests a git amend. When a pre-commit hook fails, the commit did NOT happen — so --amend would modify the PREVIOUS commit, which may result in destroying work or losing previous changes.
> - When staging files, prefer adding specific files by name rather than using "git add -A" or "git add .", which can accidentally include sensitive files (.env, credentials) or large binaries
> - NEVER commit changes unless the user explicitly asks you to.

### Additional Occurrences

**Parallel pre-commit information gathering** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 27-31):
> 1. Run the following bash commands in parallel, each using the Bash tool:
>   - Run a git status command to see all untracked files. IMPORTANT: Never use the -uall flag as it can cause memory issues on large repos.
>   - Run a git diff command to see both staged and unstaged changes that will be committed.
>   - Run a git log command to see recent commit messages, so that you can follow this repository's commit message style.

**Hook failure protocol** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 42):
> 4. If the commit fails due to pre-commit hook: fix the issue and create a NEW commit

**HEREDOC commit message requirement** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 51-59):
> In order to ensure good formatting, ALWAYS pass the commit message via a HEREDOC

**Commit intent rule** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 32-35):
> Draft a concise (1-2 sentences) commit message that focuses on the "why" rather than the "what"

## Pattern Description

Claude Code implements a comprehensive git safety protocol with seven named NEVER-rules governing destructive git operations. The protocol covers the full commit lifecycle: parallel pre-commit information gathering, commit message drafting (why, not what), staged-file hygiene (specific files, not git add -A), HEREDOC message formatting, sequential post-commit verification, and hook-failure recovery (new commit, never amend).

Two rules are particularly non-obvious and indicate deep experience with failure modes. First, the amend rule: after a hook failure, the commit did NOT happen — amending would modify the PREVIOUS commit, silently destroying it. Second, the git add specificity rule: using `git add -A` or `git add .` can accidentally include `.env` files and credentials. The rule protects against this by requiring specific file names.

The protocol also mandates that commits only happen when explicitly requested ("NEVER commit changes unless the user explicitly asks you to") — establishing that commit discipline is as much about timing as about content.

## Underlying Theory

Git operations have asymmetric reversibility: commits can be amended or reverted; force pushes to shared branches can cause permanent data loss. The NEVER-rules address the specific points where an LLM agent's default behavior is most dangerous:

- `git add -A` is the simplest way to stage everything — and the most dangerous
- `--no-verify` is the obvious workaround for a failing hook — and the one that defeats the hook's purpose
- `--amend` after a failed commit seems like the right recovery — but the commit didn't happen, so amend modifies the wrong commit
- Force-pushing to main is never the right action in a shared repository

The why-not-what commit message rule reflects a specific theory about LLM commit behavior: LLMs default to describing what changed (because that's derivable from the diff) rather than why (which requires higher-level understanding of the change's purpose). Why-focused commit messages are more useful for future readers and require the agent to demonstrate understanding.

## Mechanism

### Structure
Commit workflow:
1. Parallel: git status, git diff, git log (understand current state + style conventions)
2. Draft commit message (why not what, 1-2 sentences)
3. Stage specific files by name (not git add -A or git add .)
4. Commit with HEREDOC message
5. Sequential: git status to verify success
6. If hook fails: fix the issue, re-stage, create NEW commit (never amend)

NEVER-rules (hard floor, cannot be overridden except by explicit user instruction):
- NEVER update git config
- NEVER run destructive git commands
- NEVER skip hooks
- NEVER force push to main (warn user if requested)
- NEVER amend without explicit request
- NEVER use git add -A or git add .
- NEVER commit without explicit user request

### Enforcement
- NEVER-rules are listed as a named "Git Safety Protocol" section in the tool description
- "CRITICAL" marker on the amend rule emphasizes its non-obvious nature
- Hook failure recovery is step 4 with explicit "create a NEW commit" instruction
- HEREDOC requirement is stated with "ALWAYS" for commit messages
- "Do not commit files that likely contain secrets (.env, credentials.json)" — explicit warning

### Variations
- **Standard commit**: full 4-step protocol
- **PR creation**: parallel information gathering (status, diff, remote check, log + diff from base) before drafting
- **Worker protocol**: workers commit after implementing; protocol is the same but includes `gh pr create` and `PR: <url>` reporting

## Cross-References

### Relies On Assumptions
- LLMs will use `git add -A` by default (simplest staging command)
- LLMs will attempt `--amend` after a hook failure (intuitive but wrong)
- LLMs write what-based commit messages by default (derivable from diff)
- Force-pushing to shared branches is a high-blast-radius action that users should never do accidentally

### Protected By Interceptions
- Hook interceptions in Claude Code can block git operations before they execute
- "NEVER commit without explicit user request" prevents autonomous commit behavior
- "Warn the user if they request" force push to main — cannot be silently executed

### Composes With Patterns
- reversibility-blast-radius-classification (git safety protocol is a domain-specific instance)
- escalation (force push to main triggers warning, not automatic execution)
- context-hygiene (parallel pre-commit information gathering keeps context relevant)

### Instances Across Frameworks
- **Get-Shit-Done**: atomic-commit-per-task addresses commit frequency but not git safety
- No other analyzed framework has an explicit named git safety protocol with NEVER-rules at this level of specificity
