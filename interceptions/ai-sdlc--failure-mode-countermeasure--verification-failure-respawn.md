# Interception: VerificationFailure — Respawn Dev With Verification stderr (Budget 2)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Developer-output that fails verification — `pnpm build`/`test`/`lint`/`format` exits non-zero during the developer subagent's verify stage; without auto-retry the work is stranded and operator must intervene
- **Delivery Mechanism**: orchestrator-failure-patterns.yaml `VerificationFailure` mode with budget=2 + re-spawn with combined stderr feedback
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 34-37
- **Quote**:
> - mode: VerificationFailure
>   budget: 2
>   escalateImmediately: false
>   description: 'pnpm build/test/lint/format exits non-zero in dev verify stage. Re-spawn dev with combined verification stderr feedback.'

## The Interception

### Trigger
The developer subagent runs `pnpm build && pnpm test && pnpm lint && pnpm format:check` as part of the verify stage. Any non-zero exit triggers the handler.

### Redirect
Capture stderr from the failing command(s). Re-spawn the developer subagent with the combined stderr as additional context. Up to 2 attempts. After budget exhaustion, escalate to `needs-human-attention`.

### Mechanism
Per-handler implementation in the playbook. The stderr capture is structured: for each failing command, capture last N lines + exit code. The respawn message includes the captured output formatted as actionable feedback.

## Failure Mode Analysis

### What Goes Wrong Without This
Developer subagent's verify fails (e.g., a lint warning the agent didn't notice). Without auto-retry the worker is stuck — it can't proceed to push (the pre-push hook would also reject). Operator must look at the failure, prompt the developer to fix, and rerun manually.

### How Common Is This Failure
Common. Lint/format/test failures are routine.

### Model Specificity
General.

## Layering

### Layer Depth
First-order failure-mode handler. Layered with:
- The developer's own verify-before-commit step (pre-existing check)
- The pre-push coverage gate (later structural backstop)

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent
- `ai-sdlc--failure-mode-countermeasure--reviewer-major-critical-respawn` — sibling iteration mechanism
- `ai-sdlc--attention-director--pre-commit-checklist-injection` — the pre-emptive surface

### Guards Pattern
Guards the autonomous-loop's progress under verify failures. Reinforces the iterative-refinement pattern.

### Based On Assumption
Verify failures are usually fixable in 1-2 attempts (typos, missing imports, format drift). Beyond 2 attempts the failure is structural and needs human attention.

## Effectiveness

### Evidence of Effectiveness
- Budget=2 reflects typical lint-fix-test cycle length.
- Per-handler test coverage.
- Combined stderr feedback is the signal the developer needs.

### Potential Weaknesses
- Combined stderr can be too long.
- Iterative respawns consume API budget.
- Some failures need code change beyond the developer's tool scope (e.g., dependency upgrade).

### Comparable Approaches
Standard auto-retry pattern. AI-SDLC's distinction is the explicit budget + stderr-as-feedback semantics.

## Theory Linkage

Supports **error-theory** at the architectural level: verification failures are bounded by retry budget. Supports **economic-theory** at the iteration cap level.
