# Interception: Anti-Fabrication "Use contextFiles, Don't Assume"

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Path fabrication — the LLM, knowing the conventional spec-driven layout (`proposal.md`, `design.md`, `tasks.md`), hard-codes those paths in its reasoning rather than reading the actual `contextFiles` map emitted by the CLI, leading to read-failures or wrong-file-edits when the schema is non-default
- **Delivery Mechanism**: prompt-text (single-line guardrail in apply-change and verify-change skills)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 150 (skill body), 307 (command body)
- **Quote**:
> - Use contextFiles from CLI output, don't assume specific file names

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 53-58, 143-150 (full Guardrails block)
- **Quote**:
> 4. **Read context files**
>
>    Read every file path listed under `contextFiles` from the apply instructions output.
>    The files depend on the schema being used:
>    - **spec-driven**: proposal, specs, design, tasks
>    - Other schemas: follow the contextFiles from CLI output
>
> ...
>
> **Guardrails**
> - Keep going through tasks until done or blocked
> - Always read context files before starting (from the apply instructions output)
> ...
> - Use contextFiles from CLI output, don't assume specific file names

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 43, 57, 96, 211, 226, 265
- **Quote**:
> ```bash
> openspec instructions apply --change "<name>" --json
> ```
>
> This returns the change directory and `contextFiles` (artifact ID -> array of concrete file paths). Read all available artifacts from `contextFiles`.

## The Interception

### Trigger
Activates whenever apply or verify is operating on a change. Pattern-matched against the agent's natural inclination to write `Read('openspec/changes/<name>/proposal.md')` directly, bypassing the JSON contract. The trigger fires especially when the agent has previously seen a spec-driven workflow and the *next* invocation happens to be on a non-default schema (e.g., a community schema where the artifacts are `spec/tests/implementation/docs` instead of `proposal/specs/design/tasks`).

### Redirect
Reasoning is redirected from "I know what files exist" to "the CLI tells me which files exist." The agent's `Read` tool calls must be sourced from `contextFiles` keys/values, not from inferred conventional paths. This routes path knowledge through a runtime authority (the CLI) rather than a training-time prior (the conventional layout).

### Mechanism
Two-layer prompt mechanism:
1. *Procedural step* (lines 53-58 of apply-change.ts): explicit `**Read context files**` step that names `contextFiles` as the source.
2. *Negative guardrail* (line 150): the imperative `don't assume specific file names`.

The two layers are needed because step 4 alone could be read by the agent as "this time, follow contextFiles, but next time use the conventional path I know." The guardrail line catches the next-time case.

The instruction-loader-side reinforcement: `instructions apply --change <name> --json` returns `contextFiles` as a typed `artifact ID -> array of file paths` map, structurally distinct from the conventional set. The schema-resolution chain (`change-metadata.ts → resolveSchemaForChange`) means the same change can be on different schemas across calls, making any fixed-path assumption unsafe.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent assumes `proposal.md / design.md / tasks.md`, runs `Read` on those paths, and either:
1. Gets a file-not-found error on a non-spec-driven schema (and possibly retries with another guess, increasing latency).
2. Reads the wrong file (a same-named file in a different schema layout).
3. Implements against stale assumptions because the schema's `apply.tracks` field points to a *different* tracking file (e.g., `tasks.md` vs `implementation.md`).

The most insidious failure is silent: the agent reads a non-existent file, treats the empty result as "no constraints," and produces an artifact unbound by the actual specs. This is the failure the `apply.tracks` schema field exists to prevent.

### How Common Is This Failure
Schema diversity is the entire point of OpenSpec's customization model (`docs/customization.md`: project-local `openspec/schemas/`, user-global `~/.local/share/openspec/schemas/`, community schemas like `superpowers-bridge`). The framework explicitly anticipates non-default schemas, which means the failure mode is structural, not edge-case.

### Model Specificity
Strong in any model trained on spec-driven workflows (most LLMs as of 2026). The conventional spec-driven layout is in countless tutorials, blog posts, and prior agent prompts the model has seen. The trained prior is hard to override; it requires a specific path-source authority and a guardrail naming the failure.

## Layering

### Layer Depth
First-order interception against path fabrication. Stacks with `open-spec--priority-override--cli-json-as-source-of-truth` (priority-override layer) — the CLI is the authority for *all* state, not just paths.

### Related Interceptions
- `open-spec--priority-override--cli-json-as-source-of-truth` — the broader CLI authority that this rule instantiates
- `open-spec--attention-director--apply-instructions-contextfiles-map` — the attention director that *forces* the contextFiles consultation
- `open-spec--priority-override--per-change-schema-pin` — `.openspec.yaml` pins the schema, which is *why* the agent cannot infer paths from project defaults

### Guards Pattern
Guards the schema-agnostic skill pattern. OpenSpec's value proposition includes "schema-agnostic by design" — every workflow skill must work for arbitrary schemas. Path fabrication breaks this contract and makes skills implicitly schema-coupled.

### Based On Assumption
- LLMs have strong priors about conventional file layouts and will use those priors as ground truth
- Schema diversity exists and matters
- The CLI emits authoritative state; the agent must consume rather than reproduce it

## Effectiveness

### Evidence of Effectiveness
- Both the procedural step *and* the guardrail-list reminder appear in apply-change.ts, in both skill and command surfaces (4 instances total). Two-layer redundancy suggests observed evasion of single-layer prompting.
- The `Other schemas: follow the contextFiles from CLI output` clause explicitly anticipates the non-default case — calibration evidence.
- `verify-change.ts` reuses the same pattern, propagating the rule to multiple skills.

### Potential Weaknesses
- The agent could read `contextFiles` and *also* read conventional paths as a "belt and suspenders" measure — wastefully but not destructively.
- The rule does not generalize to other CLI fields (`outputPath`, `dependencies`, `unlocks`) — the agent could fabricate values for those without violating this specific rule.
- For the default spec-driven schema, the conventional names happen to be correct, so the agent's prior is reinforced 80% of the time. The rule fires too rarely for the model to fully internalize it.

### Comparable Approaches
- **Spec Kit**: `spec-kit--priority-override--template-resolution-precedence.md` — closest analog. Both frameworks route path/template knowledge through a precedence chain rather than agent inference.
- **BMAD**: step files contain explicit file paths; no comparable interception because BMAD doesn't expose schema variability to the agent.
- **Claude Code**: `claude-code--attention-director--memory-file-pre-flight-selection.md` — adjacent in spirit (force consultation of an authoritative source before acting), different in domain (memory files vs. schema files).
