# Interception: Parallel Delta Merge Has No Conflict UX (Structural Gap Documentation)

## Metadata
- **Framework**: OpenSpec
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Silent loss of sibling scenarios / requirements when parallel changes archive in unfavorable order — “successful” archive with corrupted source of truth
- **Delivery Mechanism**: prompt-text (engineering doc + framework report) + **absence** of CLI blocking
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: openspec-parallel-merge-plan.md
- **Lines**: 8–13
- **Quote**:
> ## Observed Failure Mode
> …
> - When Change B archives, `buildUpdatedSpec` sees a `MODIFIED` block for `Slash Command Configuration` and replaces the requirement with the four-scenario variant shipped in that change. Because that file never learned about Windsurf, the Windsurf scenario disappears.
> - There is no warning, diff, or conflict indicator—the archive completes successfully, and the source-of-truth spec now omits a shipped scenario.

## The Interception

### Trigger
Two or more changes **overlap** a requirement's delta archive order; maintainer runs archive without manual rebase.

### Redirect
There is **no automatic redirect** in 1.3.1 — the “interception” is **meta**: the merge plan and framework report **name the failure** and propose phased remediation (fingerprints, `change sync`, conflict markers). Contributors are expected to adopt **process discipline** until code exists.

### Mechanism
- **Transparency as weak countermeasure**: engineers are warned; not the same as runtime blocking
- Bulk-archive skill attempts **agentic** mitigation but does not change `buildUpdatedSpec` semantics

## Failure Mode Analysis

### What Goes Wrong Without This
Silent spec drift; shipped behavior no longer documented; tests/docs diverge from “approved” capability.

### How Common Is This Failure
Infrequent for single-developer flows; **more common** on multi-agent or multi-dev teams touching the same capability.

### Model Specificity
Not model-specific — **structural** merge hazard.

## Layering

### Layer Depth
**Meta-interception** — documents hazard that other interceptions (verify, warn-not-block archive) do **not** catch.

### Related Interceptions
- Anti-hallucination CLI JSON authority (orthogonal — does not validate merged spec history)

### Guards Pattern
- `open-spec--organizational--parallel-safety-and-merge-plan-gap.md`

### Based On Assumption
- `open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md`

## Effectiveness

### Evidence of Effectiveness
Engineering plan exists; problem is **acknowledged in-repo** (reduces “unknown unknown”).

### Potential Weaknesses
Readers may ignore docs; **no CLI guard** means no enforcement.

### Comparable Approaches
Git merge conflicts; Spec Kit constitution gate (different axis)
