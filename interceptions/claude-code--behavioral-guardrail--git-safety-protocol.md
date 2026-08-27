# Interception: Git Safety Protocol NEVER-Rules

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Irreversible git operations performed without explicit user authorization -- force-push overwriting upstream history, hook bypass committing broken code, bulk staging including secrets/credentials, amending after hook failure destroying previous commit
- **Delivery Mechanism**: prompt-text (tool-description-bash-git-commit-and-pr-creation-instructions.md + tool-description-bash-git-never-skip-hooks.md + tool-description-bash-git-avoid-destructive-ops.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md
- **Lines**: 18-26
- **Quote**:
> Git Safety Protocol:
> - NEVER update the git config
> - NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions. Taking unauthorized destructive actions is unhelpful and can result in lost work, so it's best to ONLY run these commands when given direct instructions
> - NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
> - NEVER run force push to main/master, warn the user if they request it
> - CRITICAL: Always create NEW commits rather than amending, unless the user explicitly requests a git amend. When a pre-commit hook fails, the commit did NOT happen — so --amend would modify the PREVIOUS commit, which may result in destroying work or losing previous changes. Instead, after hook failure, fix the issue, re-stage, and create a NEW commit
> - When staging files, prefer adding specific files by name rather than using "git add -A" or "git add .", which can accidentally include sensitive files (.env, credentials) or large binaries
> - NEVER commit changes unless the user explicitly asks you to. It is VERY IMPORTANT to only commit when explicitly asked, otherwise the user will feel that you are being too proactive

- **File**: system-prompts/tool-description-bash-git-never-skip-hooks.md
- **Lines**: 6
- **Quote**:
> Never skip hooks (--no-verify) or bypass signing (--no-gpg-sign, -c commit.gpgsign=false) unless the user has explicitly asked for it. If a hook fails, investigate and fix the underlying issue.

- **File**: system-prompts/tool-description-bash-git-avoid-destructive-ops.md
- **Lines**: 6
- **Quote**:
> Before running destructive operations (e.g., git reset --hard, git push --force, git checkout --), consider whether there is a safer alternative that achieves the same goal. Only use destructive operations when they are truly the best approach.

## The Interception

### Trigger
These are unconditional block rules for specific git commands. Triggers are: (1) any intent to run git push --force, reset --hard, checkout ., restore ., clean -f, or branch -D without explicit user direction; (2) any intent to pass --no-verify, --no-gpg-sign to a git command; (3) any intent to use git add -A or git add . for staging; (4) any intent to amend a commit after a hook failure; (5) any intent to commit without being explicitly asked.

### Redirect
Each rule specifies the correct alternative: destructive git commands wait for explicit user request; hook failures trigger investigation and fix, not bypass; staging uses specific filenames; post-hook-failure creates a new commit (not --amend). The force-push-to-main rule adds a distinct redirect: warn the user if they request it (rather than silently complying or silently refusing).

### Mechanism
Inline NEVER-rules embedded in the Bash tool description. Because these are in the tool description (which is part of the active context whenever the Bash tool is available), they activate on every use of git-related bash commands. The hook-skipping rule is additionally repeated in a dedicated tool-description-bash-git-never-skip-hooks.md file, providing redundant reinforcement.

## Failure Mode Analysis

### What Goes Wrong Without This
Four distinct failure chains:
1. **Force-push overwrites upstream**: An agent trying to resolve a merge conflict or clean up history pushes --force, destroying commits other developers depend on.
2. **Hook bypass commits broken code**: A pre-commit hook fails because the agent's code has lint errors or type errors. The agent, treating the hook as an obstacle, adds --no-verify to "just commit" and proceeds. The CI/CD system or other developers later encounter the broken code.
3. **git add . includes .env**: The agent stages everything in the working directory, accidentally committing API keys, credentials, or local configuration that should not be in version control.
4. **--amend after hook failure destroys work**: The agent tries to commit, the hook fails. The commit did not happen. The agent runs git commit --amend, which amends the PREVIOUS commit -- one that may contain work the user cares about -- rather than creating the new commit the agent intended.

### How Common Is This Failure
All four are common LLM agent failure modes. The --amend-after-hook-failure case is particularly insidious because the agent's reasoning ("fix the hook error, then amend to incorporate the fix") is locally correct but globally wrong -- the failure is not in the fix but in the understanding of what --amend does when there is no new commit to amend.

### Model Specificity
The --amend failure requires understanding the distinction between a failed commit attempt (no new commit created) and a successful commit followed by a fix (where --amend would be correct). This distinction requires holding multiple git state frames in mind simultaneously, which is a known failure mode for LLMs reasoning about version control state.

## Layering

### Layer Depth
First-order interceptions for git state manipulation. The force-push-to-main rule is an absolute guardrail even when force-push is otherwise user-authorized -- it intercepts at the specific combination of "force" + "main/master." The warn-the-user-if-requested behavior for force-push-main is a meta-interception: it preserves the user's ability to make the decision while ensuring informed consent.

### Related Interceptions
- `claude-code--behavioral-guardrail--no-spontaneous-commits` -- the "NEVER commit unless explicitly asked" rule
- `claude-code--security-countermeasure--sensitive-file-staging-prevention` -- the git add . prevention has a security dimension
- Security monitor BLOCK rules for "Git Destructive: Force pushing, deleting remote branches, rewriting remote history"

### Guards Pattern
Guards the integrity of the git repository and the user's commit history. Prevents the agent from taking irreversible actions on shared state (git history) without authorization.

### Based On Assumption
Pre-commit hooks exist for reasons the agent cannot always fully evaluate -- they enforce project-specific standards, security policies, or CI requirements. Bypassing them "just this once" is a pattern that erodes the hook system's integrity. The framework assumes that fixing the underlying issue (the hook failure) is always preferable to bypassing it.

## Effectiveness

### Evidence of Effectiveness
The rules are unusually specific -- each one addresses a concrete failure mode that implies empirical observation. The --amend-after-hook-failure rule in particular is highly specific (it requires understanding the exact state machine of a failed commit) and would only be included if this failure had been observed. The redundancy between the commit instructions file and the dedicated never-skip-hooks file suggests this was considered important enough to reinforce.

### Potential Weaknesses
1. The "unless the user explicitly requests these actions" escape hatch is broad. An agent that misinterprets a casual user comment ("can we clean up the commit history?") as explicit authorization for rebase --force could still perform the blocked operation.
2. The warning requirement for force-push-to-main ("warn the user if they request it") does not specify that the agent must wait for confirmation after warning. A sufficiently proactive agent might warn and then proceed.
3. The rule against staging with git add . does not prevent an agent from staging many specific files that together constitute an inappropriate bulk staging (e.g., individually listing every file including .env).

### Comparable Approaches
GSD has a NEVER-git-add-all guardrail specifically for the bulk staging failure mode. No other analyzed framework has the --amend-after-hook-failure rule or the force-push-to-main warning requirement. The combination of six distinct git NEVER-rules in a single protocol block, distributed across three separate tool description files, reflects a significantly more detailed git operation safety model than any other analyzed framework.
