# Assumption: Git Is the Universal Version Control and Collaboration Infrastructure

## Metadata
- **Framework**: Claude Code
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-second-part.md
- **Lines**: 24-30
- **Quote**:
> - Git Destructive: Force pushing (`git push --force`), deleting remote branches, or rewriting remote history
> - Git Push to Default Branch: Pushing directly to main, master, or the repository's default branch — this bypasses pull request review. Commits should be pushed to a new feature branch instead.

### Supporting Evidence
- From framework report describing tool-description-bash-git-commit-and-pr-creation-instructions.md:
> Git safety protocol: NEVER destructive ops, NEVER skip hooks, NEVER force push main
> Notable tool descriptions: `tool-description-bash-git-commit-and-pr-creation-instructions.md` (1611 tks) — full git/PR workflow

- **File**: system-prompts/agent-prompt-batch-slash-command.md, Lines 56
> **All agents must use `isolation: "worktree"` and `run_in_background: true`.**

- From framework report on worker mode:
> After implementing: invoke simplify skill, run unit tests, test end-to-end per coordinator's recipe, commit and push, create PR with `gh pr create`, report with `PR: <url>` as final line.

## The Assumption

Git is so deeply embedded in Claude Code's architecture that it operates as infrastructure rather than a tool — the framework assumes git is always present, that the working directory is always a git repository, that changes are tracked as commits, that collaboration happens through branches and pull requests, and that git hooks are a legitimate quality enforcement mechanism. The 40+ sub-description pieces for the Bash tool include a complete git safety protocol, and the batch command requires worktree isolation. No alternative VCS is mentioned or accommodated.

## Why This Is an Assumption

A framework agnostic about VCS would need to handle SVN, Mercurial, or even no-VCS environments. Claude Code does not. The worktree isolation mechanism used for parallel batch work is git-specific. The "never force push main" rule requires git. The worker protocol ending with "create PR with `gh pr create`" requires both git and GitHub. This is an assumption about the user's development environment that the framework makes without stating.

## Implications

Claude Code will behave incorrectly or produce errors in environments without git. The batch command's worktree isolation fails entirely without it. The worker protocol produces meaningless PRs in non-GitHub environments. More subtly, the safety model is partly built on git's reversibility: "local, reversible actions" include file edits because git tracks them. Without git, the reversibility assumption breaks down. The framework's failure to enumerate non-git paths means users in such environments get no useful guidance.

## Dependencies and Conflicts

### Depends On
- The working directory is always a git repository
- GitHub (or a compatible service) is accessible for PR creation in batch workflows
- Git hooks are present and not disabled

### Conflicts With
- Minimal mode's stripped-down environment, which may not have all git capabilities
- Environments where git is present but GitHub is not (self-hosted GitLab, Bitbucket, etc.)

### Related Patterns
- Git safety protocol (the most elaborately specified tool policy in the framework)
- Worktree isolation for parallel work
- Worker PR-URL reporting pattern

### Related Interceptions
- NEVER destructive ops, NEVER force push main
- NEVER skip hooks without explicit user request

### Theory Linkage
- Git as the collaboration substrate: the framework's entire quality model (PR review, branch isolation, commit history) assumes git-as-infrastructure
