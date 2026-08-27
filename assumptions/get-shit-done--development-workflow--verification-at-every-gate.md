# Assumption: Every Transition Requires Verification

## Metadata
- **Framework**: get-shit-done
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 95-102
- **Quote**:
> Defense in Depth: Multiple layers prevent common failure modes:
> - Plans are verified before execution (plan-checker agent)
> - Execution produces atomic commits per task
> - Post-execution verification checks against phase goals
> - UAT provides human verification as final gate

### Supporting Evidence
- **File**: agents/gsd-plan-checker.md — Dedicated agent validates plans will achieve phase goals before execution.
- **File**: agents/gsd-verifier.md — Dedicated agent verifies actual codebase state against phase goals after execution.
- **File**: get-shit-done/references/verification-patterns.md, lines 1-5 — "Existence ≠ Implementation. A file existing does not mean the feature works."
- **File**: commands/gsd/audit-milestone.md — Milestone-level verification checks requirement coverage.

## The Assumption

GSD assumes that agent output is unreliable enough to warrant verification at every transition point: plans are verified before execution, execution is verified after completion, phases are verified before advancing, and milestones are verified before completion. This creates 8+ verification mechanisms (plan-checker, verifier, UAT, integration-checker, UI-auditor, nyquist-auditor, milestone audit, gap closure). The framework believes that without verification at each gate, errors compound through subsequent phases.

## Why This Is an Assumption

This level of verification is unusual even for human development workflows. Most CI/CD pipelines have 1-2 quality gates (tests + code review), not 8+. The assumption is that agent output is significantly less reliable than human output, justifying the overhead. A framework that trusted agent output more would reduce verification to final integration testing.

## Implications

Each verification step adds latency and token cost. A single phase might involve: plan-checker validation → execution → verifier check → UAT → gap closure → re-verification. This can double the cost compared to unverified execution. But it also catches stubs, missing wiring, and hallucinated completions that would be much more expensive to fix later.

## Dependencies and Conflicts

### Depends On
- Verification agents can actually detect failures (not just rubberstamp)
- The cost of verification is less than the cost of undetected failures
- Goal-backward verification is effective at catching real problems

### Conflicts With
- Speed-optimized workflows that trust agent output
- "Ship fast, fix later" development philosophies

### Related Patterns
- Goal-backward verification (cognitive pattern driving all verification)
- 4-level verification depth (verification methodology)
- Gap closure cycle (recovery when verification finds problems)

### Related Interceptions
- Stub detection patterns (specific failure mode verification catches)
- Must-haves system (structured verification targets)
