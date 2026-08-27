# Interception: maxFilesPerChange = 15 + Validate Agent Output

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Sprawling PR — agent expands a focused task into a sprawling rewrite touching many unrelated files, producing a PR that reviewers cannot meaningfully review and merge-queue conflicts cannot easily resolve
- **Delivery Mechanism**: `.ai-sdlc/agent-role.yaml` `maxFilesPerChange: 15` + `validate-agent-output.ts` validator that emits a warning when exceeded
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 18-19
- **Quote**:
> constraints:
>   maxFilesPerChange: 15

- **File**: orchestrator/src/validate-agent-output.ts
- **Lines**: 76-83
- **Quote**:
> // 2. File count
> if (ctx.filesChanged.length > ctx.constraints.maxFilesPerChange) {
>   violations.push({
>     rule: 'max-files',
>     message: `Changed ${ctx.filesChanged.length} files (max ${ctx.constraints.maxFilesPerChange}). Split this change into smaller PRs.`,
>     severity: 'warning',
>   });
> }

## The Interception

### Trigger
The validator runs after the developer subagent returns; if `filesChanged.length > 15`, a `max-files` warning is added to the violations list.

### Redirect
Warning-level (not error) — the run can still proceed, but the violation is logged and surfaced to the operator. The intent is to nudge agents toward smaller PRs rather than blocking large legitimate refactors.

### Mechanism
Declarative threshold in `agent-role.yaml` consumed by the pure validator function. The validator runs after the developer subagent returns and is invoked by the pipeline runner. Returns `{ passed, violations }` — the pipeline decides whether to escalate based on severity.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent reads "fix the lint warning in this file" and decides to fix lint warnings in 47 files. PR opens with 47-file diff. Reviewers cannot context-switch through all files. Merge-queue rebase conflicts with every sibling PR. Operator must split manually.

### How Common Is This Failure
Common for LLMs that interpret "fix the lint warnings" as "fix all lint warnings everywhere." The warning threshold encourages but doesn't force tighter scope.

### Model Specificity
General. Some models have higher tendency to over-extend scope than others.

## Layering

### Layer Depth
First-order with explicit severity calibration. Layered with:
- The `requireTests: true` constraint (sibling validator rule)
- The `blockedPaths` glob deny (separate validator rule)
- The reviewer-side Scope Discipline principle (review-principles.md Principle 7)

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--require-tests-validator-rule` — sibling validator rule
- `ai-sdlc--behavioral-guardrail--blocked-paths-glob-deny` — sibling validator rule
- `ai-sdlc--thought--context-awareness-before-flag` — reviewer-side scope discipline

### Guards Pattern
Guards the incremental-delivery pattern. Reinforces the small-PR cultural norm without making it a hard block (legitimate refactors do exist).

### Based On Assumption
Agents over-extend scope by default; a 15-file threshold catches the most egregious cases while allowing legitimate work. Warning rather than error preserves operator override without enabling silent bypass.

## Effectiveness

### Evidence of Effectiveness
- Pure-function validator is fully testable.
- Threshold is configurable per-project via the YAML.
- Distinguishes warning (15+ files) from error (blocked path) — calibrated severity.

### Potential Weaknesses
- Warning-level means a determined agent can ignore. Relies on the runner's downstream handling.
- 15 is project-specific; some projects legitimately need higher.
- Doesn't catch line-count bloat — separate `maxLinesPerPR` guardrail exists.

### Comparable Approaches
BMAD has anti-scope-creep token-budget; AI-SDLC's approach is file-count + line-count, both pure-function checks.

## Theory Linkage

Supports **economic-theory** in the cost-quality-tradeoff direction: large PRs are economically costly (review attention, merge-queue collisions); the warning encourages smaller units. Supports **quality-theory** at the process-correct level by enforcing review-feasibility at the validator boundary.
