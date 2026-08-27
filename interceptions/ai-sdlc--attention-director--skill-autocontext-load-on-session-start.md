# Interception: SKILL `autoContext: true` Auto-Load

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Selective skill loading — Claude Code's default skill behavior is "load when invoked"; a governance skill that loads only when explicitly invoked would miss the start-of-session window when context is most malleable
- **Delivery Mechanism**: SKILL.md frontmatter `autoContext: true` declaration
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md
- **Lines**: 1-5
- **Quote**:
> ---
> name: ai-sdlc-governance
> description: AI-SDLC project governance rules, workflow expectations, and pre-commit checklist. Loaded automatically at session start.
> autoContext: true
> ---

- **File**: .claude/skills/ai-sdlc-governance/SKILL.md (line 1-6)
- **Quote**: Same frontmatter with `autoContext: true` (project-side duplicate)

## The Interception

### Trigger
Session start. The Claude Code harness scans installed skills; any skill with `autoContext: true` is loaded into the session's context automatically.

### Redirect
The skill's body (governance rules, pre-commit checklist, git flow, cross-harness review table, testing rules) is added to the model's context at session start.

### Mechanism
Claude Code platform feature: skill frontmatter `autoContext: true` triggers automatic load (vs. `autoContext: false` or omitted, which requires explicit invocation). AI-SDLC opts into auto-load explicitly.

## Failure Mode Analysis

### What Goes Wrong Without This
Skill loaded only when explicitly invoked. Operator starts a session, doesn't invoke the skill, model has no skill-level governance. SessionStart hook injection partially covers the gap, but skill content (workflow expectations, PR workflow, cross-harness table) is richer than the hook content.

### How Common Is This Failure
The framework treats auto-load as the *correct default* for governance skills. Without it, the skill is opt-in, which the framework explicitly rejects.

### Model Specificity
N/A — this is a platform-feature semantics.

## Layering

### Layer Depth
First-order attention-director. Layered with:
- SessionStart hook (parallel context injection)
- CLAUDE.md operator manual (reading at session start)
- Two SKILL files: plugin and project (duplication-for-reliability — different install paths)

### Related Interceptions
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — parallel surface
- `ai-sdlc--priority-override--plugin-paths-vs-project-paths` — the precedence of plugin vs project skill files

### Guards Pattern
Guards the context-injection pattern at the skill layer. Skills provide longer-form guidance (workflow expectations, examples) that the SessionStart hook doesn't deliver due to its terseness.

### Based On Assumption
Skills are heavyweight enough that the framework deliberately chooses to pay the context cost upfront rather than expect agents to discover the skill via search.

## Effectiveness

### Evidence of Effectiveness
- Both plugin and project versions declare `autoContext: true`.
- The skill content covers ground the hook doesn't (Git Flow, Workflow Expectations, PR Workflow, Review Policy, Project Structure, Cross-harness review, Testing).
- Duplication across plugin and project paths handles install-mode variation.

### Potential Weaknesses
- Costs context tokens at every session start.
- The two SKILL files can drift (the framework report notes the plugin version is longer and includes the cross-harness table).
- A user can disable autoContext via Claude Code config, breaking the assumption.

### Comparable Approaches
Most frameworks rely on imperative slash command bodies or operator manuals. AI-SDLC's distinction is the *automated* skill-loading via frontmatter.

## Theory Linkage

Supports **externalization-theory** in the prosthetic-cognition direction: workflow knowledge lives in a skill file, auto-loads at session start. Supports **compliance-theory** structure-based: the load is automated, not requested.
