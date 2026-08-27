# Interception: Schema Resolution Chain (Project > User > Package)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: priority-override
- **Target Failure Mode**: Authority-confusion — when multiple schema definitions exist (project-local, user-global, package-built-in), the agent might use the wrong one (e.g., the latest package version's spec-driven schema when the project has pinned an older fork)
- **Delivery Mechanism**: structural-constraint (resolver code) + prompt-text in skills
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/artifact-graph/resolver.ts`
- **Lines**: 49-91
- **Quote**:
> /**
>  * Resolves a schema name to its directory path.
>  *
>  * Resolution order (when projectRoot is provided):
>  * 1. Project-local: <projectRoot>/openspec/schemas/<name>/schema.yaml
>  * 2. User override: ${XDG_DATA_HOME}/openspec/schemas/<name>/schema.yaml
>  * 3. Package built-in: <package>/schemas/<name>/schema.yaml
>  *
>  * When projectRoot is not provided, only user override and package built-in are checked
>  * (backward compatible behavior).
>  */
> export function getSchemaDir(
>   name: string,
>   projectRoot?: string
> ): string | null {
>   // 1. Check project-local directory (if projectRoot provided)
>   if (projectRoot) {
>     const projectDir = path.join(getProjectSchemasDir(projectRoot), name);
>     const projectSchemaPath = path.join(projectDir, 'schema.yaml');
>     if (fs.existsSync(projectSchemaPath)) {
>       return projectDir;
>     }
>   }
>
>   // 2. Check user override directory
>   const userDir = path.join(getUserSchemasDir(), name);
>   const userSchemaPath = path.join(userDir, 'schema.yaml');
>   if (fs.existsSync(userSchemaPath)) {
>     return userDir;
>   }
>
>   // 3. Check package built-in directory
>   const packageDir = path.join(getPackageSchemasDir(), name);
>   const packageSchemaPath = path.join(packageDir, 'schema.yaml');
>   if (fs.existsSync(packageSchemaPath)) {
>     return packageDir;
>   }
>
>   return null;
> }

- **File**: `src/core/artifact-graph/instruction-loader.ts`
- **Lines**: 165-187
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

## The Interception

### Trigger
Always-on. Activates whenever the framework loads any schema — every CLI command that touches the artifact graph triggers `resolveSchema`. The resolution chain runs automatically; the agent does not explicitly choose between layers.

### Redirect
The agent's "what schema is this?" question is redirected from "look at the project default" to "follow the resolution chain." This means:
- Project-local schemas (`openspec/schemas/<name>/schema.yaml`) take precedence over user-global and package-built-in.
- A change pinned to schema X via `.openspec.yaml` keeps using X even if the project default later switches to Y.
- An explicit `--schema <name>` flag overrides everything.

The redirect prevents the agent from taking shortcuts based on its trained prior ("OpenSpec uses spec-driven by default") and routes schema decisions through a deterministic precedence chain.

### Mechanism
*Structural-constraint*: the resolver enforces the precedence order in code. There is no agent-side decision; the agent calls `resolveSchema(name, projectRoot)` and gets back the right schema. This is one of OpenSpec's purest structural enforcements.

The mechanism has *two* nested chains:
1. **Inside the resolver**: project > user > package (3 directories searched in order).
2. **Inside `loadChangeContext`** (`instruction-loader.ts:165-187`): explicit `schemaName` parameter > `.openspec.yaml` metadata > default `'spec-driven'`.

The composition is significant: the *which schema name* is resolved by chain 2, the *where to find that schema* is resolved by chain 1. The two chains are orthogonal; they don't interact except by composition.

The agent-facing surface of this rule is in `new-change.ts:30-37` and `new-change.ts:74`:
> Use the default schema (omit `--schema`) unless the user explicitly requests a different workflow.
> ...
> Pass --schema if using a non-default workflow

The prompt-side rule explicitly defers to the structural mechanism.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the resolution chain, the agent reading "what schema does this change use?" would have several plausible answers:
- The schema specified in the latest `openspec/config.yaml` (project default).
- The schema named in `.openspec.yaml` (per-change pin).
- The schema the user *currently* prefers globally.
- The schema the agent's training data treats as canonical.

Disagreement between these produces:
- Mid-change schema swaps (the agent uses spec-driven for proposal, then switches to a different schema for tasks because the project default was changed mid-flight).
- Lost project-local schema customizations (the agent uses the package built-in instead of the project's fork).
- User-global override surprises (the user thought they'd globally swapped to a different schema; their old project still uses the original).

The resolution chain pins the answer deterministically.

### How Common Is This Failure
The framework supports `openspec schema init/fork/validate/which` commands explicitly, indicating schema customization is a first-class workflow. The chain is necessary because schema diversity is anticipated, not exceptional.

### Model Specificity
Not LLM-specific — this is a CLI-side data-flow rule. But its design *protects* the agent from making bad inferences: the agent never has to reason about precedence; the resolver does it.

## Layering

### Layer Depth
First-order priority-override at the structural level. Layered with the per-change `.openspec.yaml` pin (`open-spec--priority-override--per-change-schema-pin`), which sits inside the chain at level 2 of the loadChangeContext sub-chain.

### Related Interceptions
- `open-spec--priority-override--per-change-schema-pin` — the change-time decision that becomes part of this resolution chain
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader pattern (CLI emits authoritative state, including the resolved schema name)
- `open-spec--thought--anti-fabrication-use-contextfiles` — adjacent pattern (don't infer paths)

### Guards Pattern
Guards the schema-customization pattern. Without deterministic precedence, customization breaks because the agent might inadvertently use the upstream version.

### Based On Assumption
- Schema diversity is real and intentional
- A precedence chain is more reliable than agent inference
- Project-level decisions should beat user-level decisions (so users can fork without affecting their projects)
- Per-change pinning matters for stability over the change's lifetime

## Effectiveness

### Evidence of Effectiveness
- The `getSchemaDir` function and `loadChangeContext` function each have explicit comment blocks documenting the resolution order — calibration evidence (the order is intentional, not accidental).
- The `--schema` CLI flag exists as the highest-priority override, providing an escape hatch for cases where the chain is wrong.
- `listSchemasWithInfo` in `resolver.ts:224-302` has a `source: 'project' | 'user' | 'package'` field on each schema, surfacing the chain to the user.

### Potential Weaknesses
- The chain is enforced at resolution time but not at *write* time. An agent could fabricate a schema-name in its output (e.g., "you're using spec-driven") without consulting the resolver.
- The chain protects schema *files* but not schema *behavior changes*. If a project-local fork drifts from the package built-in, both still resolve correctly but the agent's training prior may be calibrated against the package version.

### Comparable Approaches
- **Spec Kit**: `spec-kit--priority-override--template-resolution-precedence.md` — closest analog. Both frameworks chain template/schema resolution. Spec Kit's chain is similarly directional but less elaborated (no per-change pinning).
- **BMAD**: workflow files are package-only; no comparable chain.
- **Claude Code**: memory file pre-flight selection (`claude-code--attention-director--memory-file-pre-flight-selection.md`) is structurally adjacent — both order multiple authority sources.
