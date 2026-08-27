# Pattern: Four-Level Verification Depth

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/verification-patterns.md
- **Lines**: 1-5
- **Quote**:
> Existence ≠ Implementation. A file existing does not mean the feature works. Verification must check:
> 1. Exists — File is present at expected path
> 2. Substantive — Content is real implementation, not placeholder
> 3. Wired — Connected to the rest of the system
> 4. Functional — Actually works when invoked

### Additional Occurrences
- **agents/gsd-verifier.md** — Must-haves verification uses the same levels (truths, artifacts, wiring, key links).
- **agents/gsd-executor.md**, lines 391-396 — Pre-summary stub scanning checks for substantive vs. placeholder content.
- **get-shit-done/references/verification-patterns.md**, lines 57-115 — Component, API route, schema, and hook verification checklists all follow this 4-level structure.

## Pattern Description

The 4-level verification depth is a cognitive framework for evaluating whether code artifacts are genuinely implemented. Each level is strictly more demanding than the previous:

1. **Existence**: File is present at the expected path (trivially satisfiable)
2. **Substantive**: Content is a real implementation, not a placeholder — no TODO/FIXME, no empty returns, no hardcoded values, no placeholder text
3. **Wired**: The artifact is connected to the rest of the system — imports resolve, props are used, API calls exist, database queries return results to callers
4. **Functional** (Data Flowing): The artifact works end-to-end when invoked — real data flows through it, not static/mock content

Levels 1-3 can be verified programmatically (grep-based checks). Level 4 typically requires human verification or integration testing.

## Underlying Theory

LLMs exhibit a "completion gradient" — they satisfy easier requirements first and skip harder ones. Creating a file (Level 1) is trivial. Adding plausible-looking code (Level 2) requires more effort. Wiring it to other components (Level 3) requires understanding the system. Making real data flow (Level 4) requires integration. Without this framework, verification stops at Level 1 or 2, and agents report success on skeleton implementations.

## Mechanism

### Structure
1. For each must-have artifact, check Existence (file path)
2. For each existing artifact, check Substantive (grep for stub patterns)
3. For each substantive artifact, check Wired (grep for imports, props usage, API calls)
4. For wired artifacts, check Functional (run/invoke or flag for human verification)

### Enforcement
- **Structural**: Verification-patterns.md provides per-type checklists (React components, API routes, schemas, hooks/utilities, environment config)
- **Agent-level**: Verifier agent applies this framework during goal-backward verification
- **Pre-completion**: Executor scans for stubs before writing SUMMARY.md

### Variations
- **React components**: Checks for JSX content, state/prop usage, event handlers, import resolution
- **API routes**: Checks for database queries, response content, error handling, input validation
- **Database schemas**: Checks for field completeness, relationships, migration status
- **Hooks/utilities**: Checks for meaningful return values, usage in other files

## Cross-References

### Relies On Assumptions
- Agents produce stubs and placeholders (LLM behavior assumption)
- SUMMARY.md claims cannot be trusted (LLM behavior assumption)

### Protected By Interceptions
- Stub detection patterns (grep-based enforcement of Level 2)
- Verifier distrust directive (prevents trusting executor claims)

### Composes With Patterns
- Goal-backward verification (provides the verification targets that this pattern evaluates)
- Gap closure cycle (triggered when 4-level checks find failures)

### Instances Across Frameworks
- Superpowers framework's "verify-before-claim" pattern operates at a simpler level — it requires evidence before assertions but doesn't define a structured depth hierarchy.
