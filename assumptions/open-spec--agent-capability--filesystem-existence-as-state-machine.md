# Assumption: Filesystem Existence Is a Sufficient State Machine for Workflow Progress

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/artifact-graph/instruction-loader.ts
- **Lines**: 185-200
- **Quote**:
> // Resolve schema: explicit > metadata > default
>   const resolvedSchemaName = resolveSchemaForChange(changeDir, schemaName);
>
>   const schema = resolveSchema(resolvedSchemaName, projectRoot);
>   const graph = ArtifactGraph.fromSchema(schema);
>   const completed = detectCompleted(graph, changeDir);

### Supporting Evidence
- **File**: src/core/artifact-graph/instruction-loader.ts, lines 322-353 — `formatChangeStatus` derives `done`/`ready`/`blocked` purely from the `completed` set computed by `detectCompleted`, which is itself the artifact graph applied against filesystem existence (the artifact's `generates` glob matched against the change directory). There is no separate state DB, no `.openspec-state.json`, no `.lock` file.
- **File**: schemas/spec-driven/schema.yaml, lines 5-7 and 30-31 — each artifact carries a `generates: <path>` field (`proposal.md`, `specs/**/*.md`, etc.). "Done" = matching files exist.
- **File**: src/core/templates/workflows/archive-change.ts, lines 41-45 — task completion is determined by reading `tasks.md` and counting `- [ ]` vs `- [x]` checkbox markers. Even apply-phase progress lives inline in the task file.
- **File**: src/core/templates/workflows/continue-change.ts, lines 113-115 — "Verify the artifact file exists after writing before marking progress" — agents check the filesystem directly to confirm progress.
- **Phase 1 framework report**: "Filesystem as state. 'done' status is computed from file existence (`detectCompleted` in `state.ts`); there is no JSON state file to drift. The artifact graph is recomputed on every CLI call."

## The Assumption

OpenSpec assumes filesystem state — file existence patterns plus checkbox markers in `tasks.md` — is a complete and reliable model of workflow progress. Whether an artifact is `done` is decided by whether the file matching its `generates` glob exists; whether an apply task is complete is decided by `- [x]` vs `- [ ]`. There is no separate state database, no lock file, no transactional manifest. Agents and the CLI both read the same filesystem to reconstruct the workflow status on every call.

## Why This Is an Assumption

This is a structural design choice that bets the filesystem cannot lie. A framework with the opposite assumption would maintain an explicit state DB (e.g., `.openspec/state.json` with `{artifact_id: "done", completed_at: ..., completed_by: ...}`), so that "done-ness" is decoupled from file presence and protected against accidental file recreation, partial writes, race conditions between parallel agents, or filesystem inconsistencies. By collapsing state into the artifact files themselves, OpenSpec accepts certain risks (a partially-written `tasks.md` looks "ready"; a manually-recreated file looks "done") in exchange for radical simplicity and zero state drift between sessions.

## Implications

This drives several distinctive properties: (1) **Stateless agents.** No agent needs to "load state" — they just `openspec status --json` and the CLI re-derives everything. (2) **Manual editing is first-class.** Users can hand-edit any artifact at any time without breaking a state machine; the next CLI call re-reads the world. (3) **Parallel-change risk surfaces only at archive time** — `openspec-parallel-merge-plan.md` documents that the same trait (no per-change fingerprint of "the spec I started from") is exactly what enables silent data loss when two changes touch the same requirement. (4) **No notion of in-progress vs done-but-stale** — a 0-byte `proposal.md` reads as `done` until validation runs. (5) Archive uses the date in the directory name (`YYYY-MM-DD-<name>`) as the only history mechanism, which means same-day re-archives must collide with each other.

## Dependencies and Conflicts

### Depends On
- The host filesystem is fast and consistent enough that re-globbing on every CLI call is cheap.
- Agents will not create empty placeholder files that pass the existence check but contain nothing.
- Tasks parsing (`- [ ]` / `- [x]`) is robust to unicode quirks and indentation variations (validator backstops some of this).

### Conflicts With
- BMAD's `bmad--agent-capability--file-system-as-state-machine.md` shares the spirit but BMAD also tracks per-step state; OpenSpec is even more minimal — it only tracks file existence.
- Frameworks that require a write-ahead log or transactional state (some MLOps tools).
- The "OpenSpec parallel merge" failure mode (see `open-spec--threat-model--known-data-loss-cascade-documented-not-mitigated.md`) is a direct consequence of this assumption being too thin to support concurrent edits.

### Related Patterns
- Recompute-on-demand artifact graph
- Stateless idempotent CLI calls
- Checkbox-as-progress-record

### Related Interceptions
- "Verify the artifact file exists after writing before marking progress" (continue-change.ts:115) — protects this assumption from "wrote but file missing" failures.
- Validator's hidden-requirement detection inside fenced code blocks (per Phase 1) — protects against false-positive presence.

### Theory Linkage
- Strongly supports an Externalization Theory positioned toward `prosthetic-cognition` (state lives in artifact files, not in the agent's working memory).
- Anti-positions OpenSpec on a Quality Theory toward `outcome-correct`: "done" is whether the artifact exists and validates, not whether the agent followed a specific process.
