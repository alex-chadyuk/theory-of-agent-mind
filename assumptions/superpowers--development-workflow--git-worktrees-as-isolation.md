# Assumption: Git Worktrees Are the Standard Isolation Mechanism for All Development Work

## Metadata
- **Framework**: superpowers
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/using-git-worktrees/SKILL.md
- **Lines**: 209-217
- **Quote**:
> **Called by:**
> - **brainstorming** (Phase 4) - REQUIRED when design is approved and implementation follows
> - **subagent-driven-development** - REQUIRED before executing any tasks
> - **executing-plans** - REQUIRED before executing any tasks
> - Any skill needing isolated workspace

### Supporting Evidence
- **File**: skills/using-git-worktrees/SKILL.md, lines 7-8 — Git worktrees as primary isolation: "Git worktrees create isolated workspaces sharing the same repository, allowing work on multiple branches simultaneously without switching."
- **File**: skills/using-git-worktrees/SKILL.md, lines 100-130 — Auto-detection assumes specific toolchains: "Node.js: if [ -f package.json ]; then npm install; fi. Rust: if [ -f Cargo.toml ]; then cargo build; fi. Python: if [ -f requirements.txt ]; then pip install -r requirements.txt; fi. Go: if [ -f go.mod ]; then go mod download; fi."
- **File**: skills/finishing-a-development-branch/SKILL.md, lines 42-44 — Completion process assumes git workflow: "git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null"
- **File**: skills/finishing-a-development-branch/SKILL.md, lines 138-143 — Cleanup assumes worktree exists: "Check if in worktree: git worktree list | grep $(git branch --show-current)"
- **File**: skills/subagent-driven-development/SKILL.md, lines 236-237 — "Never start implementation on main/master branch without explicit user consent" — assumes branch-based workflow.
- **File**: skills/subagent-driven-development/SKILL.md, lines 268-269 — "**superpowers:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting"
- **File**: skills/writing-plans/SKILL.md, lines 17 — "**Context:** This should be run in a dedicated worktree (created by brainstorming skill)."

## The Assumption

The framework assumes that all development work occurs within a git repository and that git worktrees are the standard mechanism for workspace isolation. Every execution path (brainstorming, SDD, executing-plans) requires worktree setup as a prerequisite. The framework further assumes a specific toolchain ecology: Node.js (npm), Rust (cargo), Python (pip/poetry), and Go (go mod) are the supported environments for auto-detection. The completion workflow assumes git-based version control with branches, merges, and optional PR creation through `gh`. There is no provision for non-git workflows, monorepo-specific tooling, or projects that don't use the four detected ecosystems.

## Why This Is an Assumption

Git worktrees are a specific isolation mechanism among many. Docker containers, virtual environments, separate checkouts, or even simple branch switching could provide isolation. Worktrees have specific requirements (git version support, filesystem space for multiple checkouts, compatible toolchain that works across linked worktrees). Some projects can't use worktrees: shallow clones, submodule-heavy repos, or repos with git LFS may have worktree compatibility issues. The auto-detection of four toolchains assumes these are the primary ecosystems; projects using other tools (Maven, Gradle, .NET, Ruby, Elixir, Zig) would need manual setup. A framework making fewer assumptions might ask about isolation preferences or detect the environment more broadly.

## Implications

The worktree assumption makes git a hard dependency for the entire framework. Projects not using git (or using SVN, Mercurial, or no VCS) cannot use the execution pipeline at all. The auto-detection of four specific toolchains means projects using other build systems will have a partially-broken setup experience. The finishing-a-development-branch skill's four options (merge, PR, keep, discard) are all git-specific operations. The requirement to verify `.gitignore` coverage for worktree directories adds an implicit step to every workflow. The framework's cost model for isolation (creating a full worktree + running setup + baseline tests) may be significant for large projects.

## Dependencies and Conflicts

### Depends On
- Project uses git as version control
- Git version supports worktrees
- Filesystem has space for multiple working copies
- Project toolchain is one of the four auto-detected ecosystems (or user handles setup)
- Tests can run in a fresh worktree without additional configuration

### Conflicts With
- Non-git version control systems
- Container-based isolation approaches
- Projects with complex setup not captured by auto-detection
- Monorepos where worktrees may interact with workspace-level tooling

### Related Patterns
- Pipeline (worktree setup is a mandatory pipeline stage)
- Context injection (worktree provides clean filesystem context)

### Related Interceptions
- "Never start implementation on main/master branch without explicit user consent" — enforces branch isolation
- Safety verification (check .gitignore) — prevents worktree contents from being committed
