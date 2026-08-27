# Pattern: Parallel Safety Gap at Archive (Documented, Unimplemented)

## Metadata
- **Framework**: OpenSpec
- **Domain**: organizational
- **Pattern Type**: parallel-safety
- **Rigidity**: emergent (current behavior) / mandatory intent (remediation plan)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: openspec-parallel-merge-plan.md
- **Lines**: 15–19
- **Quote**:
> ## Root Causes
> 1. **Replace-only semantics.** `buildUpdatedSpec` performs hash-map substitution of requirement blocks and cannot merge or compare individual scenarios (`src/core/archive.ts:455`-`src/core/archive.ts:526`).
> 2. **Missing base fingerprint.** Changes do not persist the requirement content they were authored against, so the archive step cannot tell if the live spec diverged.
> 3. **Single-level granularity.** The delta language only understands requirements. Even if we introduced scenario-level parsing, we would still lose sibling edits without an accompanying merge strategy.
> 4. **Lack of conflict UX.** The CLI never forces contributors to reconcile parallel updates. There is no equivalent of `git merge`, `git rebase`, or conflict markers.

### Additional Occurrences
- **File**: openspec-parallel-merge-plan.md, lines 3–13 — problem summary and observed failure mode (silent scenario loss)
- **Assumption entry**: `open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md`

## Pattern Description

OpenSpec **claims parallel change folders** as a first-class workflow and ships **bulk-archive** to ease multi-change completion, but the **core archive primitive remains replace-only at requirement granularity** without fingerprints or conflict UX. **Parallel safety is therefore incomplete**: the framework documents a **known structural gap** (data loss under interleaved archives) that organizational patterns like bulk-archive mitigate only partially via agentic prompting, not via algorithmic merge guarantees.

## Underlying Theory

**True parallel-safe** specs need either **commutative operations** (scenario-level CRDT-style) or **mandatory reconcile points** (git-like). OpenSpec's bet is that **markdown deltas + human discipline** suffice for many teams; the merge plan admits that bet **breaks down** for concurrent MODIFIED on the same requirement.

## Mechanism

### Structure
- **Intended**: detect → block/rebase → merge (`openspec-parallel-merge-plan.md` phased design)
- **Actual (1.3.1)**: replace block in `buildUpdatedSpec`; optional bulk-archive reasoning layer on top

### Enforcement
- None at CLI hard-stop for diverged bases — **absence** is the pattern's signature

### Variations
- Teams manually serialize archives or avoid touching same requirement concurrently (social parallel-safety)

## Cross-References

### Relies On Assumptions
- `open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md`

### Protected By Interceptions
- `open-spec--failure-mode-countermeasure--parallel-delta-no-conflict-ux-structural-gap.md` (documents the absence as countermeasure-shaped honesty, not a fix)

### Composes With Patterns
- `open-spec--organizational--fan-out-fan-in-bulk-archive.md`

### Instances Across Frameworks
- Spec Kit isolated-failure / no cascade defense (different failure shape); git-native workflows

### Theory Linkage
- **Error Theory** (architectural hazard), **Quality Theory** (outcome can be wrong while process “succeeds”)

## Economic Attributes
- **Cost Tier**: catastrophic tail risk — cheap until parallel collision
- **When to Skip**: single-threaded team or strictly disjoint capabilities
- **Tradeoff**: Shipping speed and markdown simplicity vs. **integrity under parallelism**
