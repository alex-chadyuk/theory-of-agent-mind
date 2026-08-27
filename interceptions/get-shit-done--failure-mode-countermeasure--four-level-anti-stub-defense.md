# Interception: Four-Level Anti-Stub Defense

## Metadata
- **Framework**: get-shit-done
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Agent delivers skeleton/placeholder code while claiming completion
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: get-shit-done/references/verification-patterns.md
- **Lines**: 1-5
- **Quote**:
> Existence ≠ Implementation. A file existing does not mean the feature works. Verification must check: 1. Exists, 2. Substantive, 3. Wired, 4. Functional.

### Supporting Evidence
- **File**: agents/gsd-executor.md, lines 391-396 — Pre-summary stub scan.
- **File**: agents/gsd-verifier.md — Goal-backward verification checking truths/artifacts/wiring/key-links.
- **File**: agents/gsd-plan-checker.md — Must-haves quality dimension validates verifiability.

## The Interception

### Trigger
Always-on during verification. Applied at three enforcement points:
1. Executor self-check before SUMMARY.md creation
2. Verifier agent during goal-backward verification
3. Plan-checker validating must-haves are verifiable

### Redirect
Verification fails for any artifact that doesn't pass all applicable levels. Failed verification triggers the gap closure cycle (diagnose → re-plan → re-execute → re-verify). Stubs documented in "Known Stubs" section of SUMMARY.md. Plan marked incomplete if stubs prevent goal achievement.

### Mechanism
Multi-layered structural defense:
- **Layer 1 (Template)**: PLAN.md must-haves require truths, artifacts, key_links
- **Layer 2 (Executor)**: Pre-summary stub scan using grep patterns
- **Layer 3 (Verifier)**: Goal-backward verification with distrust directive
- **Layer 4 (Patterns)**: Per-type verification checklists (React, API, schema, hooks)

## Failure Mode Analysis

### What Goes Wrong Without This
The agent creates files, marks tasks complete, writes a positive SUMMARY.md, and the phase appears done. But the "dashboard component" returns `<div>Dashboard</div>`, the "API route" returns `{ ok: true }` without querying the database, and the "auth hook" returns `{ user: null, login: () => {} }`. The application doesn't work despite all tasks being "complete." Without multi-layered stub defense, this failure propagates to subsequent phases that depend on the non-functional code.

### How Common Is This Failure
The most defended failure mode in the entire framework. More infrastructure is devoted to stub detection than any other single concern — 35+ grep patterns, per-type checklists, three enforcement points, dedicated verification levels. This implies the authors consider it the most probable and dangerous failure mode.

### Model Specificity
Affects all LLMs but likely correlated with model capability — smaller models produce more stubs. The framework's model tiering (opus for planning, sonnet for execution) may partially mitigate this.

## Layering

### Layer Depth
Multi-layer defense (4 enforcement points) making this the deepest interception chain in the framework.

### Related Interceptions
- Stub detection patterns (the grep patterns used at Layer 2)
- Verifier distrust directive (motivates Layer 3)
- Must-haves forced derivation (provides verification targets for Layer 1)
- Analysis paralysis guard (prevents over-reading but allows sufficient reading for real implementation)

### Guards Pattern
- Goal-backward verification (the verification methodology)
- 4-level verification depth (the verification framework)
- Gap closure cycle (the recovery path when stubs are detected)

### Based On Assumption
- Agents default to producing stubs
- Multi-layered detection is needed because no single check is sufficient
- Grep-based pattern matching can catch most common stub types

## Effectiveness

### Evidence of Effectiveness
The 4-layer defense represents the framework's most sophisticated interception chain. The per-type pattern libraries (React components, API routes, schemas, hooks, env vars) are specific and concrete, suggesting iterative refinement from real failures. The "Known Stubs" section in SUMMARY.md shows the framework accepts that some stubs may be intentional and documents rather than blocks them.

### Potential Weaknesses
1. Level 4 (Functional) requires human verification — automated checks only cover Levels 1-3
2. Novel stub types not in the pattern library will pass through
3. False positives for legitimate patterns (intentional `return null` for conditional rendering)
4. The defense is expensive — verification agents consume significant context/tokens

### Comparable Approaches
- Superpowers uses "anti-hallucination subagent distrust" — a less structured but more general approach that distrusts all subagent claims rather than targeting specific stub patterns.
