# Interception: Never Git Add All

## Metadata
- **Framework**: get-shit-done
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Accidental inclusion of unrelated, generated, or sensitive files in commits
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 317-319
- **Quote**:
> Stage task-related files individually (NEVER `git add .` or `git add -A`):
> ```bash
> git add src/api/auth.ts
> git add src/types/user.ts
> ```

## The Interception

### Trigger
Any impulse to use `git add .`, `git add -A`, or similar blanket staging commands.

### Redirect
Agent must stage files individually by explicit path: `git add src/api/auth.ts`. After staging, agent must check for untracked files (`git status --short | grep '^??'`) and either commit them if intentional or add them to `.gitignore` if generated.

### Mechanism
Prompt-text guardrail using NEVER language in the executor agent definition, with explicit positive alternative (individual file staging).

## Failure Mode Analysis

### What Goes Wrong Without This
`git add .` includes everything modified or untracked in the working directory — generated files (node_modules, build output), configuration with secrets (.env), temporary files, editor artifacts, and changes from other parallel agents. In GSD's parallel execution model, multiple agents may be modifying files simultaneously. `git add .` from one agent could accidentally stage another agent's in-progress changes, causing merge conflicts or corrupted state.

### How Common Is This Failure
Very common as a default LLM behavior. Most training data shows `git add .` as the standard staging command. Without explicit prohibition, agents default to it for convenience.

### Model Specificity
Applies to all LLMs. This is a training data bias — `git add .` appears far more frequently in examples and tutorials than individual file staging.

## Layering

### Layer Depth
First-order interception. Directly prevents the unwanted behavior.

### Related Interceptions
- Parallel commit safety (individual staging prevents cross-agent contamination)
- Scope boundary enforcement (staging should match task scope)

### Guards Pattern
- Atomic commit per task (each commit should contain only that task's changes)

### Based On Assumption
- Per-task atomic commits require precise staging
- Parallel agents may have overlapping working directories

## Effectiveness

### Evidence of Effectiveness
Simple, clear, absolute rule — easy for the LLM to follow. The NEVER language leaves no room for interpretation.

### Potential Weaknesses
1. Individual staging requires knowing which files were changed — possible to miss files
2. The post-commit untracked file check partially compensates for this
3. No external enforcement — agent could still use `git add .`

### Comparable Approaches
- Claude Code's own prompt (the runtime environment this analysis runs in) includes the same prohibition.
