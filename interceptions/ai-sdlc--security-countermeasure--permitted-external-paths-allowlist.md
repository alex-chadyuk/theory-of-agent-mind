# Interception: Per-Task `permittedExternalPaths` Allowlist for Cross-Repo Writes

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Path-traversal / out-of-scope writes — an agent attempts to Write/Edit a file outside the project root (sibling repo, user homedir, system path); without an allowlist any cross-boundary write is unbounded
- **Delivery Mechanism**: per-task frontmatter field `permittedExternalPaths: [...]` + PreToolUse hook reads the active task's allowlist + denies unmatched paths
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/enforce-blocked-actions.js
- **Lines**: 113-143
- **Quote**:
> // Path is OUTSIDE the project root — only allowed if the active task's
> // permittedExternalPaths covers it. The hook resolves "which task is
> // active" by walking up from the tool's cwd ... 
> const allowed = loadPermittedExternalPaths(projectAbs, toolCwd || process.cwd());
> for (const ext of allowed) {
>   const extAbs = resolve(projectAbs, ext);
>   if (absPath === extAbs || absPath.startsWith(extAbs + sep)) {
>     return; // explicit allow
>   }
> }
> ...
> if (allowed.length === 0) {
>   deny(`path '${absPath}' is outside the project root. To permit cross-repo writes for this task, add 'permittedExternalPaths' to the task frontmatter and set AI_SDLC_ACTIVE_TASK_ID before invoking the agent.`);
> }

## The Interception

### Trigger
A `Write` or `Edit` tool call with `file_path` outside the project root. Triggers per-task allowlist resolution.

### Redirect
- Resolve active task via per-worktree `.active-task` sentinel walk-up.
- Read the task file's frontmatter for `permittedExternalPaths`.
- Deny if no active task, no allowlist, or path doesn't match any allowlist entry.
- Allow if path falls under one of the allowlisted external paths.

### Mechanism
- Frontmatter parsed from `backlog/tasks/<id>.md`.
- Hook resolves active task by walking up from tool's cwd.
- Allowlist entries are prefix-matched as directory trees (path is allowed if it equals an entry or starts with `entry + sep`).
- Deny message gives actionable steps: add field to frontmatter + set env var.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent writes to `../ai-sdlc-io/some-file.md` thinking it's part of the task. Without the allowlist, any external write is permitted. Or the inverse: every external write is denied, and legitimate cross-repo work (e.g., updating an `ai-sdlc-io` sibling) can't happen.

The per-task allowlist provides per-task scope: each task's frontmatter declares exactly which external paths are in scope.

### How Common Is This Failure
Cross-repo writes are common in the framework's design (`permittedExternalPaths` is a documented frontmatter field). The allowlist is the structural defense.

### Model Specificity
N/A — hook-layer enforcement.

## Layering

### Layer Depth
First-order security-countermeasure layered with:
- `.active-task` sentinel resolution (per-worktree state)
- The hook's fail-safe behavior (allows on parse error)
- The task frontmatter as declarative source

### Related Interceptions
- `ai-sdlc--attention-director--worktree-active-task-sentinel-resolution` — the resolution path
- `ai-sdlc--behavioral-guardrail--blocked-paths-glob-deny` — sibling defense for in-project blocked paths

### Guards Pattern
Guards the cross-repo writes pattern (Pattern C) from unbounded scope. Reinforces the task-scoped operations principle.

### Based On Assumption
Cross-repo writes are legitimate but must be per-task scoped. The frontmatter is the declarative authority for which paths are in scope.

## Effectiveness

### Evidence of Effectiveness
- Two-layer scope: (a) outside-project-root check, (b) per-task allowlist.
- Hermetic tests at `enforce-blocked-actions.test.mjs`.
- Failure messages are actionable (telling the operator how to add the path).

### Potential Weaknesses
- Symlinks pointing into allowlisted paths from outside the allowlist could bypass.
- The fail-safe-allow behavior (on YAML parse error) silently disables the allowlist.
- A task whose `.active-task` sentinel is missing falls through to the env-var fallback or denies entirely.

### Comparable Approaches
GSD has prompt-injection scanning + path traversal prevention but for different threats. AI-SDLC's distinction is the *per-task* allowlist tied to backlog frontmatter.

## Theory Linkage

Anchors **threat-model/external-adversarial** at the path-traversal level. Supports **compliance-theory** structure-based: per-task scope is encoded in declarative frontmatter.
