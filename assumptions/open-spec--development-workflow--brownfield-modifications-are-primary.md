# Assumption: Most Software Work Is Modification of Existing Systems, Not Greenfield Construction

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: docs/concepts.md
- **Lines**: 22-24
- **Quote**:
> **Brownfield-first.** Most software work isn't building from scratch — it's modifying existing systems. OpenSpec's delta-based approach makes it easy to specify changes to existing behavior, not just describe new systems.

### Supporting Evidence
- **File**: README.md, lines 32 — first principle in the philosophy block: "built for brownfield not just greenfield".
- **File**: src/core/templates/workflows/sync-specs.ts, lines 33-37 — delta-spec format with ADDED / MODIFIED / REMOVED / RENAMED sections is the *primary* spec format for changes; "complete future state" specs are a legacy convention only.
- **File**: schemas/spec-driven/schema.yaml, lines 41-46 — the schema's instruction for `specs` artifact: "Delta operations (use ## headers): **ADDED Requirements**: New capabilities / **MODIFIED Requirements**: Changed behavior - MUST include full updated content / **REMOVED Requirements**: Deprecated features - MUST include **Reason** and **Migration** / **RENAMED Requirements**: Name changes only - use FROM:/TO: format".
- **File**: src/core/parsers/requirement-blocks.ts (per Phase 1 framework report) — the delta-spec parser (`parseDeltaSpec`, `normalizeRequirementName`) is dedicated machinery for the brownfield case.
- **File**: openspec/specs/openspec-conventions/spec.md, lines 123-180 — "Change Storage Convention" section is entirely about delta semantics: "Change proposals SHALL store only the additions, modifications, and removals to specifications, not complete future states."

## The Assumption

OpenSpec assumes the modal use case is modifying an existing codebase: adding a feature to an app that already runs, fixing a bug, refactoring a piece of an architecture, or renaming a requirement. The delta-spec format (ADDED/MODIFIED/REMOVED/RENAMED), the archive's "merge into main specs" model, the schema's MODIFIED-requirement workflow ("Locate the existing requirement ... Copy the ENTIRE requirement block ... Paste under `## MODIFIED Requirements` and edit"), and the "Migrating ... main spec" treatment are all engineered around the brownfield case. Greenfield (creating a new project from nothing) works but is structurally a degenerate case where every spec is ADDED.

## Why This Is an Assumption

A framework with an opposite assumption (greenfield-first) would either: (a) treat full-spec authoring as primary and delta operations as a secondary feature for migrations (Spec Kit's approach), (b) require complete future-state specs always (the legacy `openspec-conventions` documents this older convention), or (c) avoid delta semantics entirely. OpenSpec's competitive positioning ("vs. Spec Kit ... rigid phase gates, lots of Markdown") and its prioritization of delta semantics in the schema instruction reflect a deliberate inversion of the spec-kit default.

## Implications

(1) **The framework's most reasoning-intensive paths target brownfield concerns.** Sync-specs' "intelligent merging" and bulk-archive's conflict resolution exist because brownfield work creates concurrency hotspots in `openspec/specs/`. (2) **The schema validator enforces delta correctness** (`### Requirement:` headers as identifiers, normalized header matching, RFC-2119 keyword usage in MODIFIED) because parallel deltas need stable IDs to merge. (3) **The known data-loss bug** (`openspec-parallel-merge-plan.md`) is brownfield-specific: greenfield use never triggers it because there's no main spec to lose data from. The most fragile part of OpenSpec is exactly its most-claimed strength. (4) **Onboard.ts uses real codebase tasks.** Lines 73-79 search for `TODO`, `FIXME`, `console.log`, `: any` in the *user's existing* code — onboarding assumes a brownfield project to find tasks in. (5) **The README's example** (`/opsx:propose add-dark-mode`) imagines adding a feature to an existing app, not building from scratch.

## Dependencies and Conflicts

### Depends On
- Users have existing `openspec/specs/` to merge against (greenfield users start with empty specs, gradually filling them as ADDED requirements).
- The agent can correctly identify a requirement's name to match the existing spec for MODIFIED/REMOVED.
- Delta semantics are recognizable across changes (the validator backs this up).

### Conflicts With
- Spec Kit's full-spec-authoring model (greenfield-first).
- Frameworks targeting startup/MVP greenfield projects where modification flow is minor.
- OpenSpec's *own* legacy `openspec-conventions/spec.md` lines 60, 309 which documented "Clean markdown (no diff syntax)" — i.e., complete future-state specs. The current 1.3.1 architecture has moved away from this convention.

### Related Patterns
- Delta-spec format (ADDED / MODIFIED / REMOVED / RENAMED)
- Header-as-identifier pattern (normalized matching)
- Archive-as-merge-into-main-specs

### Related Interceptions
- The schema's "Common pitfall: Using MODIFIED with partial content loses detail at archive time. If adding new concerns without changing existing behavior, use ADDED instead." (`schemas/spec-driven/schema.yaml:60-61`) — anti-MODIFIED-misuse interception that exists *because* the brownfield merge is so easy to corrupt.

### Theory Linkage
- Reinforces a Specification Theory toward `formal-translation` for the change format (delta semantics are formally defined) but `collaborative-discovery` for what changes get proposed (any artifact, anytime).
- Connects to a Quality Theory toward `outcome-correct`: outcome of "spec matches deployed reality" is the post-merge state of `openspec/specs/`.
- Tension with an Error Theory: the brownfield merge model has documented `architectural` failure modes (parallel-merge data loss) that OpenSpec is still working to resolve.
