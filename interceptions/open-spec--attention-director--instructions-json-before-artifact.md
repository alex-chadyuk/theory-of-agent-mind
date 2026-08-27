# Interception: `openspec instructions <id> --json` Before Every Artifact Creation

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: attention-director
- **Target Failure Mode**: Template-and-rules drift — when creating an artifact, the agent uses its training-time prior about what proposals/specs/designs/tasks should look like, missing the project-specific template, schema instructions, context, rules, and dependency files that the framework wants the agent to consult
- **Delivery Mechanism**: prompt-text (per-artifact CLI invocation with explicit field-by-field annotations)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 57-71
- **Quote**:
>    a. **For each artifact that is `ready` (dependencies satisfied)**:
>       - Get instructions:
>         ```bash
>         openspec instructions <artifact-id> --change "<name>" --json
>         ```
>       - The instructions JSON includes:
>         - `context`: Project background (constraints for you - do NOT include in output)
>         - `rules`: Artifact-specific rules (constraints for you - do NOT include in output)
>         - `template`: The structure to use for your output file
>         - `instruction`: Schema-specific guidance for this artifact type
>         - `outputPath`: Where to write the artifact
>         - `dependencies`: Completed artifacts to read for context
>       - Read any completed dependency files for context
>       - Create the artifact file using `template` as the structure
>       - Apply `context` and `rules` as constraints - but do NOT copy them into the file

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 56-71
- **Quote**: (same pattern)

- **File**: `src/core/templates/workflows/ff-change.ts`
- **Lines**: 49-63
- **Quote**: (same pattern)

- **File**: `src/core/artifact-graph/instruction-loader.ts`
- **Lines**: 46-73
- **Quote** (the API surface):
> /**
>  * Enriched instructions for creating an artifact.
>  */
> export interface ArtifactInstructions {
>   /** Change name */
>   changeName: string;
>   /** Artifact ID */
>   artifactId: string;
>   /** Schema name */
>   schemaName: string;
>   /** Full path to change directory */
>   changeDir: string;
>   /** Output path pattern (e.g., "proposal.md") */
>   outputPath: string;
>   /** Artifact description */
>   description: string;
>   /** Guidance on how to create this artifact (from schema instruction field) */
>   instruction: string | undefined;
>   /** Project context from config (constraints/background for AI, not to be included in output) */
>   context: string | undefined;
>   /** Artifact-specific rules from config (constraints for AI, not to be included in output) */
>   rules: string[] | undefined;
>   /** Template content (structure to follow - this IS the output format) */
>   template: string;
>   /** Dependencies with completion status and paths */
>   dependencies: DependencyInfo[];
>   /** Artifacts that become available after completing this one */
>   unlocks: string[];
> }

## The Interception

### Trigger
Activates whenever the agent is about to create an artifact file. The trigger is the moment of artifact-write composition. The framework forces the agent to *first* run `openspec instructions <id> --json` and consume the response before composing any file content.

### Redirect
Agent attention is redirected from "I know what a proposal/spec/design/tasks looks like" to "the framework tells me what to write, with what structure, under what constraints, reading which deps." The redirect routes 9 distinct decisions (template, instruction, context, rules, outputPath, dependencies, unlocks, description, schemaName) through the JSON contract.

### Mechanism
Multi-layer delivery:
1. *Procedural step* (in propose, continue, ff-change): explicit `Get instructions: openspec instructions <id> --change ... --json`.
2. *Field-by-field annotation*: each JSON field is named and described inline, telling the agent how to use it.
3. *Action sequence*: read dependencies → use template → apply context/rules → write to outputPath.
4. *Structural*: the JSON response is typed (`ArtifactInstructions` interface) with 12 fields. The agent gets all the relevant scaffolding in one call.

The mechanism's distinctive feature: the JSON response *bundles everything*. There is no separate template-fetch, context-fetch, rules-fetch — one call returns all the inputs the agent needs to write the artifact correctly. This minimizes the chance the agent skips one of the inputs.

The companion `open-spec--thought--anti-mirror-constraints-for-you` interception lives in this attention-director's response handling — once the agent receives `context` and `rules`, the anti-mirror rule activates.

## Failure Mode Analysis

### What Goes Wrong Without This
Without a forced per-artifact instructions query:

1. *Generic outputs*: agent writes a proposal that follows its trained-prior structure, missing the project's preferred sections (e.g., the `Capabilities` section that OpenSpec specifically requires).
2. *Missing context-driven adjustments*: agent writes about Redis when the project context says "use SQLite for local-only tools" — context is in the project config but never reaches the agent's attention.
3. *Missing per-artifact rules*: spec-level rules (e.g., the project's `Include scenarios for Windows path handling`) don't apply because the agent doesn't know they exist.
4. *Stale dependencies*: agent writes specs without re-reading the proposal, so spec content drifts from proposal intent.
5. *Wrong output path*: agent writes to `proposal.md` when the schema's outputPath is `docs/proposal.md` — file ends up in the wrong place.

The instructions query addresses all five by making *every artifact creation* a fresh consultation of the framework's authoritative scaffolding.

### How Common Is This Failure
The fact that the same instructions-fetch pattern appears in 3 separate skills with field-by-field annotation indicates significant calibration. The redundancy suggests the framework observed agents skipping one or more inputs.

### Model Specificity
Universal. Stronger in models with rich training data on generic spec/proposal/design templates — these models have stronger priors about "what an X should look like" and need more explicit redirection to the project-specific version.

## Layering

### Layer Depth
First-order attention director at the per-artifact granularity. Layered with `open-spec--attention-director--mandatory-status-json-query` which sits at the per-workflow granularity (status before any artifact work; instructions before each specific artifact).

### Related Interceptions
- `open-spec--attention-director--mandatory-status-json-query` — broader workflow-level director
- `open-spec--attention-director--project-context-rules-injection` — the injected content this director routes attention to
- `open-spec--thought--anti-mirror-constraints-for-you` — the rule for *what to do* with context/rules (don't copy)
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader priority pattern

### Guards Pattern
Guards the *schema/template/context as contract* pattern (per Phase-1 framework report). The pattern depends on agents *consuming* the contract; this director is the consumption mechanism.

### Based On Assumption
- The framework's per-artifact scaffolding (template + instruction + context + rules + dependencies) is more accurate than the agent's training prior
- Bundling all inputs in one call minimizes skip-failures
- Field-by-field annotation prevents the agent from reading the JSON and missing important fields

## Effectiveness

### Evidence of Effectiveness
- 12-field typed response — the framework has invested in completeness so the agent has no reason to fall back to assumption.
- Field-by-field annotation in each skill, with specific guidance ("constraints for you - do NOT include in output") — calibration evidence.
- The `instruction-loader.ts` design is one of OpenSpec's larger files (369 lines) and serves *only* this purpose — the framework's central orchestration mechanism.
- The instructions-fetch pattern is repeated across propose/continue/ff-change with high consistency.

### Potential Weaknesses
- The agent could fetch the JSON and use only some fields (e.g., template but not rules).
- The 12-field response is large; agents may compress mental representation, losing fidelity to specific field content.
- Re-fetching between iterations is required (per `propose.ts:75` re-run status JSON), but the corresponding instructions re-fetch is implicit — agents may cache stale instructions across loop iterations.

### Comparable Approaches
- **Spec Kit**: `spec-kit--attention-director--constitution-loading-in-plan.md` — closely analogous. Both frameworks force constitution/context loading before plan/artifact creation.
- **BMAD**: step-file loading pattern — different mechanism (file vs. CLI) but same per-action consultation instinct.
- **Claude Code**: `claude-code--attention-director--todowrite-mid-session-injection.md` — different domain (todo state) but same per-action attention injection pattern.
