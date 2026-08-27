# Interception: Per-Change Schema Pin (`.openspec.yaml` Beats Project Default)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: priority-override
- **Target Failure Mode**: Mid-flight schema swap — when a project's default schema changes (via `openspec/config.yaml` edit) while a change is in progress, the change could be re-interpreted under the new schema, breaking the artifact graph that was built under the old one
- **Delivery Mechanism**: structural-constraint (per-change YAML pin consulted by `resolveSchemaForChange`)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/utils/change-metadata.ts` (referenced in framework report)
- **Quote** (per Phase-1 report):
> `.openspec.yaml` Per-change metadata | State file (in change folder) | Set by `openspec new change` | Pins schema + creation date; consulted by `resolveSchemaForChange` to keep a change on its original schema.

- **File**: `src/core/artifact-graph/instruction-loader.ts`
- **Lines**: 165-200
- **Quote**:
> /**
>  * Loads change context combining graph and completion state.
>  *
>  * Schema resolution order:
>  * 1. Explicit schemaName parameter (if provided)
>  * 2. Schema from .openspec.yaml metadata (if exists in change directory)
>  * 3. Default 'spec-driven'
>  *
>  * @param projectRoot - Project root directory
>  * @param changeName - Change name
>  * @param schemaName - Optional schema name override. If not provided, auto-detected from metadata.
>  * @returns Change context with graph, completed set, and metadata
>  */
> export function loadChangeContext(
>   projectRoot: string,
>   changeName: string,
>   schemaName?: string
> ): ChangeContext {
>   const changeDir = FileSystemUtils.canonicalizeExistingPath(
>     path.join(projectRoot, 'openspec', 'changes', changeName)
>   );
>
>   // Resolve schema: explicit > metadata > default
>   const resolvedSchemaName = resolveSchemaForChange(changeDir, schemaName);
>   ...
> }

- **File**: `src/core/templates/workflows/archive-change.ts`
- **Lines**: 112, 274
- **Quote** (Guardrails):
> - Preserve .openspec.yaml when moving to archive (it moves with the directory)

## The Interception

### Trigger
Always-on. Activates whenever `loadChangeContext` is called for any change — i.e., on every CLI command that operates on a change. The trigger is the resolution decision: which schema does this change use?

### Redirect
The schema decision is redirected from "use the project's current default" to "use the schema this change was created with." The `.openspec.yaml` file in the change directory pins the schema at creation time and is consulted on every load.

### Mechanism
*Structural-constraint* via the `resolveSchemaForChange` utility. The mechanism enforces:
1. *Pin at creation* — `openspec new change` writes `.openspec.yaml` with `schema: <name>` based on the project default at that moment (or the explicit `--schema` flag).
2. *Consult at every load* — every `loadChangeContext` call reads the pin before falling back to the project default.
3. *Preserve through archive* — the `.openspec.yaml` file moves with the directory when archived, so historical changes retain their original schema attribution.

The composition with `open-spec--priority-override--schema-resolution-chain` is precise: the per-change pin is *level 2* of the inner chain (`explicit > metadata > default`), and the resolved schema *name* then enters the outer chain (`project > user > package`) for *location* lookup. The two chains are orthogonal and compose to give the right answer in every case.

The agent-facing surface: skills that report `schemaName` via JSON consume this pinned value. The agent never has to compute the schema; the CLI always tells it.

## Failure Mode Analysis

### What Goes Wrong Without This
A user creates `add-oauth` under the `spec-driven` schema (proposal → specs → design → tasks). They get through proposal and specs. Then they install a community schema (e.g., `superpowers-bridge`) and update their project default. They invoke `continue-change add-oauth` to keep working.

Without the per-change pin, the agent now sees `add-oauth` under `superpowers-bridge` semantics:
- The proposal artifact may no longer be a recognized artifact ID.
- The specs already created may be in the wrong directory layout.
- The next-ready artifact is something the change wasn't built for.

The change becomes corrupted at the schema level. With the pin, `add-oauth` continues to use `spec-driven` regardless of project changes, and the user's project default applies only to *new* changes.

A second failure: the archive value of OpenSpec depends on archived changes being readable in the schema they were authored under. Without preservation through archive, historical changes become unreadable when schemas evolve.

### How Common Is This Failure
Schema evolution is anticipated (the `openspec schema fork/init/validate` commands exist for this). Project-default changes are explicit user actions; the framework cannot prevent them but can preserve change-level stability across them.

### Model Specificity
Not LLM-specific — this is CLI-side data flow. But it protects the agent from making decisions on a schema that no longer matches the change's actual structure.

## Layering

### Layer Depth
First-order priority-override at the structural level. Layered inside `open-spec--priority-override--schema-resolution-chain` as one of the two chained mechanisms.

### Related Interceptions
- `open-spec--priority-override--schema-resolution-chain` — the broader resolution chain this pin participates in
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader pattern (CLI is authority, including for schema)
- `open-spec--behavioral-guardrail--never-delete-user-config-files` — adjacent preservation pattern

### Guards Pattern
Guards the *change-as-stable-artifact* pattern. A change is meant to be a self-contained reasoning unit; schema swaps mid-flight would break that.

### Based On Assumption
- Project defaults will change; per-change stability matters more than project-wide consistency
- Archive-as-decision-history depends on historical readability under original schema
- The pin must be set at creation (not retroactively) because retroactive setting could lose information about the original intent

## Effectiveness

### Evidence of Effectiveness
- The Guardrails clause in `archive-change.ts` (`Preserve .openspec.yaml when moving to archive`) explicitly elevates archive-time preservation as a rule — calibration evidence that the framework cares about long-term schema attribution.
- The two-chain composition (inner schema-name chain + outer schema-location chain) is a deliberate architectural choice that handles the orthogonal axes of "which schema?" and "where is it?".
- `loadChangeContext` is called on every command, so the pin is consulted thousands of times across a project's lifecycle — the rule is always on.

### Potential Weaknesses
- A user can manually edit `.openspec.yaml` to change the pinned schema, breaking the change.
- The pin is set at `openspec new change` time but does not adapt if the user later realizes they wanted a different schema — they have to delete and re-create the change.
- If `.openspec.yaml` is deleted, the change falls back to project default, silently. There is no warning that the pin was lost.

### Comparable Approaches
- **Spec Kit**: branch-based feature isolation creates a similar effect (each branch is its own context); OpenSpec's per-change pin is a within-branch equivalent.
- **BMAD**: workflow `version` fields in `workflow.md` — adjacent concept (per-workflow versioning) but not a runtime authority chain.
- **Claude Code**: no comparable mechanism.
