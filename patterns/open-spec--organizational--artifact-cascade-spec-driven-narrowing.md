# Pattern: Artifact Cascade (Spec-Driven Narrowing)

## Metadata
- **Framework**: OpenSpec
- **Domain**: organizational
- **Pattern Type**: artifact-cascade
- **Rigidity**: mandatory (for default `spec-driven` schema)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: schemas/spec-driven/schema.yaml
- **Lines**: 1–28
- **Quote**:
> name: spec-driven
> version: 1
> description: Default OpenSpec workflow - proposal → specs → design → tasks
> …
> This is the foundation - specs, design, and tasks all build on this.

### Additional Occurrences
- **File**: schemas/spec-driven/schema.yaml, lines 30–35 — `specs` artifact requires proposal Capabilities and fans out to `specs/**/*.md`
- **File**: knowledge-base/frameworks/open-spec.md — describes DAG + `apply.requires` / `apply.tracks` as implementability contract

## Pattern Description

The default schema chains artifacts so **intent narrows monotonically**: `proposal` establishes rationale and capability scope; **`specs`** materialize per-capacity behavior and scenarios; **`design`** records technical approach; **`tasks`** decompose into checkboxes for apply. Later artifacts read and depend on earlier graph nodes via `requires`, so downstream work cannot pretzel around missing upstream commitment without the graph reporting `blocked` / `ready` states.

## Underlying Theory

Without a cascade, agents freely implement from chat fragments and **lose traceability** from “why” to “what we shipped.” OpenSpec encodes the belief that **stable capability specs** plus **change-scoped deltas** are the backbone of brownfield work; the artifact graph makes that backbone machine-queryable.

## Mechanism

### Structure
```
proposal (no deps) → specs → design → tasks → apply phase
```

### Enforcement
- Schema `requires` edges + `ArtifactGraph.getNextArtifacts` (filesystem completion drives `ready`)
- CLI `openspec status --json` exposes blocked/ready for skills

### Variations
- Custom schemas (community or project-local) can reshape the graph; `.openspec.yaml` pins the change to its origin schema.

## Cross-References

### Relies On Assumptions
- `open-spec--agent-capability--filesystem-existence-as-state-machine.md`
- `open-spec--development-workflow--specs-prevent-vibe-coding.md`

### Protected By Interceptions
- Mandatory `openspec status` / `openspec instructions` attention directors
- Delta-format guardrails in `schema.yaml`

### Composes With Patterns
- `open-spec--organizational--pipeline-dag-topological-order.md`
- `open-spec--cognitive--topological-order-reasoning.md`

### Instances Across Frameworks
- Spec Kit artifact cascade (constitution → spec → plan → tasks); BMAD file chain; GSD `.planning/` cascade

### Theory Linkage
- **Specification Theory** (formal-translation lean), **Externalization Theory** (prosthetic artifacts)

## Economic Attributes
- **Cost Tier**: medium — front-loaded authoring before implementation
- **When to Skip**: only by switching to a different schema profile that collapses artifacts
- **Tradeoff**: Traceability and merge semantics vs. ceremony compared to “single PROMPT.md” workflows
