# Interception: Stub Detection Patterns

## Metadata
- **Framework**: get-shit-done
- **Type**: thought
- **Target Failure Mode**: Agent claims completion while delivering placeholder/skeleton code
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: get-shit-done/references/verification-patterns.md
- **Lines**: 20-54
- **Quote**:
> Universal Stub Patterns. These patterns indicate placeholder code regardless of file type:
> Comment-based stubs: `grep -E "(TODO|FIXME|XXX|HACK|PLACEHOLDER)" "$file"`
> Placeholder text: `grep -E "placeholder|lorem ipsum|coming soon|under construction" "$file" -i`
> Empty implementations: `grep -E "return null|return undefined|return \{\}|return \[\]" "$file"`
> Hardcoded values: `grep -E "id.*=.*['\"].*['\"]" "$file"`

## The Interception

### Trigger
Agent produces code that matches any of 35+ grep patterns for stub indicators across 5 categories: comment-based stubs (TODO/FIXME), placeholder text (lorem ipsum/coming soon), empty implementations (return null/return {}), hardcoded values (static IDs/counts), and per-type red flags (React components returning `<div>Placeholder</div>`, API routes returning `{ message: "Not implemented" }`).

### Redirect
Verification fails for the artifact — it's classified as "not substantive" in the 4-level depth hierarchy. The verifier agent flags it as a gap. The executor's pre-summary stub scan catches it before the plan can be marked complete. The system prevents "task done" status on stub code.

### Mechanism
Multiple delivery mechanisms:
1. **Reference document**: verification-patterns.md provides grep patterns to all verification agents
2. **Executor self-check**: Pre-summary stub scan before SUMMARY.md creation
3. **Verifier check**: Goal-backward verification at Level 2 (Substantive)
4. **Per-type checklists**: Component, API route, schema, hook checklists with type-specific red flags

## Failure Mode Analysis

### What Goes Wrong Without This
The agent creates files that look like implementations but are functionally empty. A React component that renders `<div>Component</div>`, an API route that returns `{ ok: true }` without querying the database, a hook that returns hardcoded values. The agent reports task complete, the SUMMARY.md says everything works, but the application doesn't actually function. Without stub detection, these pass through verification because the files exist and compile.

### How Common Is This Failure
Very common. The framework devotes more infrastructure to stub detection than any other single failure mode — 35+ patterns, per-type checklists, pre-summary scanning, and dedicated verification levels. This suggests the authors have repeatedly encountered agents delivering skeleton code and claiming completion.

### Model Specificity
Affects all LLMs, though likely worse with smaller/faster models. The framework's model tiering (opus for planning, sonnet for execution in balanced mode) may partially mitigate this — more capable models produce fewer stubs.

## Layering

### Layer Depth
First-order interception at multiple enforcement points (executor self-check, verifier check, verification reference).

### Related Interceptions
- Verifier distrust directive ("Do NOT trust SUMMARY.md claims")
- Context depletion warning (stubs more likely as context fills)
- Four-level verification depth (provides the evaluation framework)

### Guards Pattern
- Goal-backward verification (the verification methodology that uses these patterns)
- Atomic commit per task (stubs get committed, enabling targeted rollback)

### Based On Assumption
- Agents default to producing stubs and placeholders
- Grep-based pattern matching can reliably detect stub code

## Effectiveness

### Evidence of Effectiveness
The extensive, per-type pattern library (React, API routes, schemas, hooks, env vars, wiring) suggests iterative refinement based on real observed stubs. The "red flags" annotations are concrete and specific — they list actual code patterns, not abstract categories.

### Potential Weaknesses
1. Pattern-based detection can miss novel stub types not in the pattern library
2. False positives possible for legitimate use of `return null` (e.g., conditional rendering)
3. Hardcoded values may be intentional in configuration or seed data
4. Level 4 (Functional) requires human verification — automated checks only cover Levels 1-3

### Comparable Approaches
- Superpowers uses "verify-before-claim" as a general principle but doesn't provide a library of specific stub detection patterns.
