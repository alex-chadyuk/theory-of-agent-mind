# Assumption: Parallel Archives Can Cascade into Silent Scenario Loss (Replace-Only Semantics)

## Metadata
- **Framework**: OpenSpec
- **Category**: threat-model
- **Explicitness**: explicit (engineering doc; not marketed to end users)
- **Strength**: hard-requirement (current implementation behavior)
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: openspec-parallel-merge-plan.md
- **Lines**: 3–14
- **Quote**:
> - Active changes apply requirement-level replacements when archiving. When two changes touch the same requirement, the second archive overwrites the first and silently drops scenarios (e.g., Windsurf vs. Kilo Code slash command updates).
> …
> - There is no warning, diff, or conflict indicator—the archive completes successfully, and the source-of-truth spec now omits a shipped scenario.

### Supporting Evidence
- **File**: src/core/specs-apply.ts, lines 283–297 — `MODIFIED` path replaces the in-memory requirement block with the delta’s `mod.raw` (“Replace block with provided raw”).
- **File**: openspec-parallel-merge-plan.md, lines 15–19 — root causes: replace-only semantics, missing base fingerprint, scenario-level granularity absent, no conflict UX.

## The Assumption

The shipped archive/apply path assumes that **requirement-level replacement** is enough to merge parallel work, or that **parallel changes will not legitimately touch the same requirement** without an intervening rebase. When that assumption is violated, **errors cascade into silent data loss**: a later archive succeeds while **dropping sibling scenarios** authored under an older view of the requirement. The framework documents this as a known blast-radius failure (not a hypothetical).

## Why This Is an Assumption

A system that modeled **cascade containment** would block or surface conflicts (fingerprints, merge markers, three-way merge, or scenario-level operations). OpenSpec 1.3.1 **does not** ship those defenses; the remediation plan is forward-looking. Until then, correctness relies on social/process discipline (avoid parallel MODIFIED on the same requirement) that the tooling does not enforce.

## Implications

Brownfield “delta specs” scale collaboration until **concurrent edits collide**; enterprise-scale parallel feature work on the same capability is the risk surface. Verify/archive warn-not-block behavior does not address this class of failure. Bulk-archive’s agentic resolution helps **multi-change** merges only where the **prompted agent** detects overlap—it does not change the core replace-only primitive.

## Dependencies and Conflicts

### Depends On
- Delta format uses whole requirement blocks as the unit of merge (`parseDeltaSpec` / `buildUpdatedSpec`).
- Filesystem success is treated as proof of archive correctness (no post-hoc diff against prior main spec).

### Conflicts With
- README positioning (“Stay organized”, predictable specs) if users interpret that as **merge-safe** under parallel changes.

### Related Patterns
- `open-spec--organizational--parallel-safety-and-merge-plan-gap`
- `open-spec--economic--bulk-archive-agentic-resolution-spend`

### Related Interceptions
- `open-spec--failure-mode-countermeasure--parallel-delta-no-conflict-ux-structural-gap`

### Theory Linkage
- Error-theory axis tilts **architectural**: failure is structural (replace-only graph), not merely psychological compliance.
