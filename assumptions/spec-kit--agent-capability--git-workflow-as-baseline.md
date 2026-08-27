# Assumption: Git Repository with Branch Management Is the Standard Development Environment

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: scripts/bash/create-new-feature.sh
- **Lines**: 291-315
- **Quote**:
> if [ "$HAS_GIT" = true ]; then
>     if ! git checkout -b "$BRANCH_NAME" 2>/dev/null; then
>         # Check if branch already exists
>         if git branch --list "$BRANCH_NAME" | grep -q .; then
>             if [ "$ALLOW_EXISTING" = true ]; then
>                 if ! git checkout "$BRANCH_NAME" 2>/dev/null; then
>                     >&2 echo "Error: Failed to switch to existing branch..."
> [...]
> else
>     >&2 echo "[specify] Warning: Git repository not detected; skipped branch creation for $BRANCH_NAME"
> fi

### Supporting Evidence
- **File**: scripts/bash/create-new-feature.sh, lines 111-158 — `check_existing_branches()` function runs `git fetch --all --prune`, scans all local and remote branches to determine next feature number, demonstrating deep git integration.
- **File**: templates/commands/specify.md, lines 64-91 — Branch naming conventions (sequential numbering or timestamp prefix) and automatic branch creation are central to the specify workflow.
- **File**: spec-driven.md, lines 21-22 — "This is supportive of a **team process**, where team-reviewed specifications are expressed and versioned, created in branches, and merged."
- **File**: templates/commands/implement.md, lines 96-101 — Project setup verification checks `git rev-parse --git-dir` to determine if the repo is a git repo, and configures ignore files accordingly.

## The Assumption

Spec Kit assumes that all projects operate within a git repository and use feature branches as the primary organizational unit for specifications. Each feature gets its own branch (e.g., `003-user-auth`), and the framework's scripts create branches, fetch remotes, and scan branch histories. While the framework gracefully degrades when git is absent (warning messages, skipped branch creation, SPECIFY_FEATURE environment variable as fallback), the entire organizational metaphor — "feature branches" containing specification directories — is built on git as the assumed version control system.

## Why This Is an Assumption

Not all development environments use git. Monorepo workflows may not use feature branches. Some teams use trunk-based development where feature branches are discouraged. Some environments (notebooks, prototyping, education) may not use version control at all. A framework making a different assumption might organize specifications by project directories, timestamps, or named workspaces independent of version control branching.

## Implications

The framework's spec-per-branch model means each feature's entire lifecycle (spec, plan, tasks, implementation) is scoped to a git branch. This enables clean separation of concurrent features and easy cleanup (delete the branch), but creates friction for non-git workflows. The graceful degradation path (SPECIFY_FEATURE environment variable + directory-based numbering) is a secondary mechanism that receives far less documentation and testing attention than the git-based primary path.

## Dependencies and Conflicts

### Depends On
- Git is installed and available in PATH
- The project directory is (typically) a git repository
- Agents can execute git commands (branch creation, checkout, fetch)
- Feature branches are an acceptable workflow for the team

### Conflicts With
- Trunk-based development workflows
- Non-git version control systems (SVN, Mercurial, Perforce)
- Environments without version control

### Related Patterns
- Feature-branch-as-specification-scope pattern
- Sequential numbering across branches for feature ordering
- Git fetch + branch scan for auto-numbering

### Related Interceptions
- The script's `HAS_GIT` check with graceful fallback warning
- `SPECIFY_FEATURE` environment variable as non-git fallback
