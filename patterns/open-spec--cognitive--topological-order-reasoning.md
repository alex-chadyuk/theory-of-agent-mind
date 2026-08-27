# Pattern: Topological-Order Reasoning over Artifact DAG

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/artifact-graph/graph.ts`
- **Lines**: 68-134
- **Quote**:
> /**
>  * Computes the topological build order using Kahn's algorithm.
>  * Returns artifact IDs in the order they should be built.
>  */
> getBuildOrder(): string[] { … }
>
> /**
>  * Gets artifacts that are ready to be created (all dependencies completed).
>  */
> getNextArtifacts(completed: CompletedSet): string[] {
>   const ready: string[] = [];
>   for (const artifact of this.artifacts.values()) {
>     if (completed.has(artifact.id)) continue;
>     const allDepsCompleted = artifact.requires.every(req => completed.has(req));
>     if (allDepsCompleted) ready.push(artifact.id);
>   }
>   return ready.sort();
> }

### Additional Occurrences
- `OpenSpec/src/core/artifact-graph/graph.ts:148-166` — `getBlocked(completed)` returns artifacts whose `requires` are not all in `completed`, with their unmet deps. This is the structural source of the `status: "blocked"` JSON state.
- `OpenSpec/src/core/artifact-graph/instruction-loader.ts:301-313` — `getUnlockedArtifacts(graph, artifactId)` computes which artifacts become `ready` once a given artifact completes. This populates the `unlocks` field in the instructions JSON.
- `OpenSpec/src/core/artifact-graph/instruction-loader.ts:320-368` — `formatChangeStatus` projects the topo-sort/ready/blocked result into the agent-visible `ChangeStatus` shape.
- `OpenSpec/schemas/spec-driven/schema.yaml:5-146` — declares `requires: []` (proposal), `requires: [proposal]` (specs, design), `requires: [specs, design]` (tasks). The DAG, not the prose order, is authoritative.
- `OpenSpec/src/core/templates/workflows/continue-change.ts:54-73` — agent is told: "Pick the FIRST artifact with `status: ready` from the status output". Reasoning is in topo order, not phase order.
- `OpenSpec/src/core/templates/workflows/propose.ts:55-77` and `ff-change.ts:46-68` — "Loop through artifacts in dependency order (artifacts with no pending dependencies first)".

## Pattern Description

OpenSpec models a workflow as a **directed acyclic graph of artifacts** (`schema.yaml.artifacts[].requires`), and the agent reasons about progress in three states derived from topological position:

- `done` — file matching `generates` glob exists on disk.
- `ready` — artifact not done, but every entry in `requires` is `done`.
- `blocked` — artifact not done and at least one `requires` entry is not done; the unmet dependencies are surfaced as `missingDeps`.

The agent **never reasons "we are at phase 2"**; it reasons "what's the next `ready` artifact?". The graph is recomputed on every invocation by `ArtifactGraph.fromSchema(schema)` + `detectCompleted(graph, changeDir)`, so reasoning is over a fresh graph projection rather than a remembered state.

This is goal-reasoning in the strict sense: the agent is given the desired terminal condition (`isComplete: true` ⇔ all artifacts in the graph are `done`) and the dependency edges, and must select the next concrete action by topo-sort, not by following a script.

## Underlying Theory

OpenSpec believes that "dependencies are enablers, not gates" (`docs/concepts.md`) — work should flow as soon as its prerequisites exist, not when a phase boundary is crossed. The DAG-with-states model captures this directly:

1. **Phase order is too rigid** — a phase pipeline forces "we must finish proposal before *anyone* touches specs", which is wrong when proposal and design happen to share no dependency edge.
2. **Linear order is too vague** — "do these in order" doesn't tell the agent which item is the next one to do *now*; it requires the agent to track a pointer.
3. **Filesystem-as-state plus DAG yields a self-correcting projection** — even if the user manually creates `design.md` out of order, the next status call will report `design: done` and adjust the ready set accordingly.

Without this pattern, agents would have to maintain a mental sequence pointer (BMAD's step-file approach) or follow a fixed pipeline (Spec Kit's specify→plan→tasks). With it, the schema author defines the dependency edges and the agent's job collapses to "consume the `ready` set."

## Mechanism

### Structure
1. Schema author declares each artifact with `id`, `generates`, `template`, `instruction`, `requires: [<deps>]`.
2. `ArtifactGraph` validates: no duplicates, all `requires` reference real IDs, no cycles (`schema.ts:50-124` — Zod + custom DFS-based cycle check).
3. On each CLI call:
   - `detectCompleted(graph, changeDir)` checks each artifact's `generates` glob against the filesystem (`state.ts:14-29`).
   - `graph.getNextArtifacts(completed)` returns sorted ready set.
   - `graph.getBlocked(completed)` returns blocked map.
   - `graph.isComplete(completed)` returns boolean.
   - Result is rendered into `formatChangeStatus` which the agent reads.
4. Agent picks next action from `ready`; CLI also reports `unlocks` so the agent can preview what comes next.

### Enforcement
- **Architectural** — the only way to know "what's next" is to call the CLI; the CLI's only way to compute that is the DAG.
- **Schema validation** — `parseSchema` rejects schemas with cycles, dangling `requires`, or duplicate IDs at load time (`schema.ts:81-124`).
- **Determinism** — both `getBuildOrder` and `getNextArtifacts` `.sort()` results so multi-ready ties are broken alphabetically; agent reasoning is reproducible across runs.
- **Prompt-level reinforcement** — `propose.ts:55-58`, `ff-change.ts:46-49`, `continue-change.ts:54-58` explicitly instruct dependency-order reasoning.

### Variations
- **Linear DAG** — default `spec-driven` schema is effectively a tree (proposal → specs/design → tasks), so the topo sort degenerates into a fixed sequence.
- **Branching DAG** — `specs` and `design` both `require: [proposal]` but neither requires the other, so the ready set after proposal is `{specs, design}` simultaneously. The agent learns this from the JSON, not the prose.
- **Custom schemas** — third-party schemas (e.g., `superpowers-bridge`) declare arbitrary DAG topologies; the same engine handles them.
- **Apply-phase override** — `schema.yaml.apply.requires` (e.g., `[tasks]`) defines a *different* terminal condition for apply, not necessarily "all artifacts done". This lets propose/ff stop creating once `applyRequires` is satisfied even if optional artifacts remain.

## Cross-References

### Relies On Assumptions
- That LLMs reason more reliably about explicit ready-sets than about implicit phase membership.
- That filesystem existence is a sufficient `done` signal (no half-written-file detection).
- That schema authors will declare honest `requires` edges (the framework cannot verify semantic dependencies).

### Protected By Interceptions
- `continue-change.ts:113`: "Never skip artifacts or create out of order" — backs up the DAG with a behavioral rule.
- Schema-load-time cycle detection (`schema.ts:81-124`) prevents impossible topologies before the agent ever sees them.

### Composes With Patterns
- `open-spec--cognitive--cli-mediated-ground-truth` — the DAG is exposed to the agent only via JSON.
- `open-spec--organizational--filesystem-is-state` — the `completed` set is filesystem-derived.
- `open-spec--organizational--artifact-dag-not-linear-pipeline` — the structural counterpart of this cognitive pattern.

### Instances Across Frameworks
- **Spec Kit**: linear pipeline with soft gates (`spec-kit--organizational--linear-pipeline-with-soft-gates`) — same dependency intuition, but encoded as command handoffs and prerequisite scripts rather than a DAG queryable at runtime.
- **BMAD**: step-file sequential reasoning (`bmad--cognitive--step-file-sequential-reasoning`) — uses physical file separation to enforce sequence; OpenSpec uses a runtime DAG instead, which is more permissive (parallel branches allowed) but less defensive against step-skipping.
- **Claude Code**: phase-gated decomposition (`claude-code--cognitive--phase-gated-decomposition`) — uses tool restrictions per phase; OpenSpec uses dependency edges per artifact. Claude Code is more rigid (mode-locked), OpenSpec is more flexible (DAG-based).

### Theory Linkage
Implements **specification-theory** at the `formal-translation` end of the spectrum (the schema is a formal DAG specification, not a co-construction artifact) but with **autonomy-theory** leaning toward `graduated-autonomy` (the agent decides which ready artifact to do, not which phase to enter). The DAG is the framework's chosen language for expressing "what must precede what" without overspecifying global order.

## Economic Attributes
- **Cost Tier**: low — graph operations are O(V+E) and the graph is tiny (default schema has 4 artifacts).
- **When to Skip**: not skippable; the artifact graph is the orchestration core.
- **Tradeoff**: maximum flexibility for schema authors and agents, at the cost of requiring an explicit declaration of dependencies. Schemas that lie about edges produce silent disorder; schemas with too few edges allow racing.
