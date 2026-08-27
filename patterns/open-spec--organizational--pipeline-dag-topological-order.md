# Pattern: Pipeline as DAG With Topological Build Order

## Metadata
- **Framework**: OpenSpec
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: mandatory (engine behavior)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/artifact-graph/graph.ts
- **Lines**: 68–113
- **Quote**:
> /**
>  * Computes the topological build order using Kahn's algorithm.
>  * Returns artifact IDs in the order they should be built.
>  */
> getBuildOrder(): string[] {
> …
>   // Start with roots (in-degree 0), sorted for determinism
>   const queue = [...this.artifacts.keys()]
>     .filter(id => inDegree.get(id) === 0)
>     .sort();

### Additional Occurrences
- **File**: src/core/artifact-graph/graph.ts, lines 115–134 — `getNextArtifacts` returns all non-completed artifacts whose `requires` are satisfied
- **File**: docs/concepts.md — “Dependencies are enablers, not gates” (philosophical qualification of the DAG)

## Pattern Description

OpenSpec represents a workflow as a **directed acyclic graph** of artifact nodes. The graph engine computes a **deterministic topological order** (Kahn's algorithm with sorted queues) and, at runtime, answers which artifacts are **ready** given which files already exist. This is a pipeline pattern where **parallelism is possible** whenever multiple nodes share satisfied prerequisites, but **ordering is never arbitrary** — it is fully determined by schema `requires` edges.

## Underlying Theory

Ad-hoc “do whatever feels next” sequencing produces **dependency bugs** and **unreviewed scope**. A DAG makes “what is unblocked?” a **single function of state**, offloading coordination from the LLM's memory to the CLI.

## Mechanism

### Structure
- Nodes: artifact IDs from `schema.yaml`
- Edges: `artifact.requires` → prerequisite artifact IDs

### Enforcement
- `ArtifactGraph.getBuildOrder()` / `getNextArtifacts()` used by status and instruction commands
- Completion inferred from filesystem globs (`generates`)

### Variations
- Schemas may be non-linear (multiple roots or join nodes); default `spec-driven` is a linear backbone with optional parallelism for independent specs

## Cross-References

### Relies On Assumptions
- `open-spec--agent-capability--agents-can-run-cli-and-parse-json.md`
- `open-spec--agent-capability--filesystem-existence-as-state-machine.md`

### Protected By Interceptions
- STOP-after-one-artifact (rate-limits how much of the DAG the agent consumes per turn)

### Composes With Patterns
- `open-spec--organizational--artifact-cascade-spec-driven-narrowing.md`
- `open-spec--cognitive--cli-mediated-ground-truth.md`

### Instances Across Frameworks
- Similar to Spec Kit's linear command chain but **machine-queryable** via JSON status

### Theory Linkage
- **Specification Theory**, **Externalization Theory**

## Economic Attributes
- **Cost Tier**: low per query (local graph + stat), high in **turn count** if agent re-queries excessively
- **When to Skip**: impossible without bypassing OpenSpec — it's the core engine
- **Tradeoff**: Predictable ordering vs. “fluid” human preference to skip steps (softened by non-blocking verify/archive)
