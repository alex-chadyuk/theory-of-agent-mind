# Interception: Pre-Commit Checklist Injection (build/test/lint/format)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Pre-commit verification omission — agent finishes implementation and immediately commits without running build/test/lint/format, producing commits that fail CI for trivially-detectable issues
- **Delivery Mechanism**: `session-start.js` injects a Pre-Commit Checklist into every session's context + repeated in SKILL.md
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/session-start.js
- **Lines**: 148-156
- **Quote**:
> ### Pre-Commit Checklist
> Before EVERY commit, run these and fix any failures:
> 1. \`pnpm build\` — TypeScript compilation
> 2. \`pnpm test\` — All tests must pass
> 3. \`pnpm lint\` — No lint errors
> 4. \`pnpm format:check\` — Run \`pnpm format\` to fix
>
> AI-SDLC: \`.husky/pre-push\` runs \`pnpm -r test:coverage\` (80% threshold) as the canonical verification gate. Run the four commands above before \`git push\` to fail fast.

- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md (lines 22-30)
- **Quote**: Same checklist with addition of `pnpm test:coverage`.

## The Interception

### Trigger
Every session start. The hook fires, injects the checklist as part of `additionalContext`.

### Redirect
Before every commit, the agent should run the four commands in order. Fix any failures before committing.

### Mechanism
Plain-text checklist in markdown. Loaded at session start via hook. Reinforced in the autoContext skill. The actual *enforcement* lives at the pre-push hook (coverage gate). The pre-commit checklist is the *attention* layer that catches the same issues earlier.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent finishes coding, runs `pnpm test` (or skips entirely), commits, pushes. Pre-push gate fails (coverage low, or lint errors that the agent didn't catch). Operator sees the failure, has to either intervene or wait for the agent to retry. The earlier the failure is detected, the cheaper to fix.

### How Common Is This Failure
Common LLM "ship-it-now" tendency. Without the checklist as visible context, agents skip the verification step.

### Model Specificity
General.

## Layering

### Layer Depth
First-order attention-director at the pre-commit boundary. Layered with:
- Pre-push hook coverage gate (structural enforcement)
- Stop-hook coverage check with `asyncRewake` (even earlier)
- CI codecov gate (latest, authoritative)

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` — structural backstop
- `ai-sdlc--failure-mode-countermeasure--deferred-coverage-asyncrewake` — earliest signal
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — parent injection mechanism

### Guards Pattern
Guards the verify-before-claim behavioral pattern. Reinforces the test-first commit-discipline at the attention layer.

### Based On Assumption
Operators want to ship clean code; the checklist makes the verification steps salient so agents don't skip them by default.

## Effectiveness

### Evidence of Effectiveness
- Specific commands rather than abstract advice.
- Same commands documented in CLAUDE.md, SKILL.md, and the hook injection (triplicate-for-reliability).
- Paired with the structural gates that catch the same failures.

### Potential Weaknesses
- Verbal attention layer; relies on the agent reading and complying.
- The checklist applies to npm-workspace projects; other build systems need adaptation.
- The agent must remember to run all four; missing one is silent until the gate fires.

### Comparable Approaches
Standard pre-commit-hook ecosystem. AI-SDLC's distinction is the *injected at session start* delivery — the checklist is in context from the first message.

## Theory Linkage

Supports **quality-theory** in the process-correct direction: verification steps are codified and made salient. Supports **error-theory** at the architectural level via the layered structural backstops.
