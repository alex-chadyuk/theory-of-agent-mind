# Pattern: Read Context Then Implement

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/apply-change.ts`
- **Lines**: 53-67, 142-150
- **Quote**:
> 4. **Read context files**
>
>    Read every file path listed under `contextFiles` from the apply instructions output.
>    The files depend on the schema being used:
>    - **spec-driven**: proposal, specs, design, tasks
>    - Other schemas: follow the contextFiles from CLI output
>
> 5. **Show current progress**
>    …
>
> **Guardrails**
> - Keep going through tasks until done or blocked
> - Always read context files before starting (from the apply instructions output)
> - …
> - Use contextFiles from CLI output, don't assume specific file names

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/continue-change.ts:67-72` — "Create the artifact file: Read any completed dependency files for context / Use template as the structure - fill in its sections / Apply context and rules as constraints when writing - but do NOT copy them into the file".
- `OpenSpec/src/core/templates/workflows/propose.ts:60-72`, `ff-change.ts:53-65` — "Read any completed dependency files for context" before writing each artifact, with `dependencies` field from instructions JSON listing which files to read.
- `OpenSpec/src/core/templates/workflows/verify-change.ts:42-43` — "Read all available artifacts from `contextFiles`".
- `OpenSpec/src/core/templates/workflows/sync-specs.ts:41-48`, `134-135` — "a. Read the delta spec to understand the intended changes / b. Read the main spec at `openspec/specs/<capability>/spec.md` (may not exist yet) / Read both delta and main specs before making changes".
- `OpenSpec/src/core/templates/workflows/explore.ts:104-110` — even in the read-only explore skill, the rule is still "Read existing artifacts for context" before referencing.

## Pattern Description

Every OpenSpec write operation is gated by a mandatory **upstream-read step** sourced from the CLI's `contextFiles` (or `dependencies`) field. The agent does not write proposals/specs/design/tasks files, does not implement code, and does not sync deltas without first reading the artifacts the CLI declares as context.

The pattern has three operational rules:

1. **CLI-declared file list** — the files to read are not hard-coded in the skill. They come from the `contextFiles` map (apply/verify) or the `dependencies` array (continue/propose/ff/new) in the instructions JSON, keyed by artifact ID.
2. **Read every listed file** — the rule is "read every file path", not "sample" or "skim". The reads are full-content.
3. **Apply context as constraint, not as paste** — the read content informs reasoning but is not copied into the output (composes with anti-mirror discipline).

The pattern is the behavioral counterpart of CLI-mediated ground truth: the CLI tells the agent what to read; the agent reads it; only then does the agent act.

## Underlying Theory

OpenSpec's threat model includes "agent implements without reading the spec it's implementing", a specific failure mode of agents that have already absorbed the gist of a task and skip context refresh. Two negative outcomes:

- **Drift from spec** — the agent implements what it remembered from the proposal turn instead of what's actually in `specs/<capability>/spec.md` (which may have been edited since).
- **Schema confusion** — when the change uses a non-default schema, the artifacts have different IDs/paths; an agent that hard-codes `proposal.md` will read the wrong file or no file at all.

The mandatory CLI-driven read step closes both gaps. The CLI knows the current schema, the current change directory, and the current artifact graph; the agent's job is to consume what the CLI declares.

The "always read before starting" rule is also calibrated to OpenSpec's "fluid not phase-locked" stance. Because artifacts can be edited between turns (proposal updated, design revised), a fresh read on every invocation maintains alignment with the latest authored intent.

The composition with anti-mirror discipline is essential: reading the context informs reasoning, but the agent is forbidden from echoing the read content into the output. This separates "input to reasoning" from "input to artifact" cleanly.

## Mechanism

### Structure
1. Skill calls `openspec instructions <id-or-apply> --change "<name>" --json`.
2. Parse the response; extract `contextFiles` (apply/verify) or `dependencies` (other skills).
3. For each listed file path: read full content.
4. Construct the artifact/code change using the read content as constraint.
5. Apply `<context>` (project background) and `<rules>` (artifact-specific rules) as additional constraints — but do not copy them into output.
6. Write to `outputPath` declared by the CLI (apply: code edits in user files; others: artifact files in change folder).

### Enforcement
- **Prompt** — every workflow file repeats "Read every file path listed under `contextFiles`" or "Read any completed dependency files for context".
- **Guardrail** — apply-change.ts:144 "Always read context files before starting (from the apply instructions output)".
- **Anti-fabrication** — "Use contextFiles from CLI output, don't assume specific file names" prevents the agent from reading wrong/missing files.
- **Schema-aware** — the rule is parameterized by `schemaName` so non-default schemas work without skill changes.

### Variations
- **Apply variant** — `contextFiles` map indexed by artifact ID (proposal/specs/design/tasks for spec-driven). Read all before implementing.
- **Continue/propose/ff variant** — read only `dependencies` (the artifacts that this artifact's `requires` lists), not all upstream artifacts. The graph constrains the read set.
- **Verify variant** — read all artifacts in `contextFiles` to audit them. Includes design.md, which apply doesn't always need.
- **Sync variant** — read both delta spec AND main spec for the same capability before merging.
- **Bulk-archive variant** — for each selected change, read its delta specs and tasks.md before deciding archive eligibility.
- **Explore variant** — read change artifacts only when the user mentions a change context, not by default.

## Cross-References

### Relies On Assumptions
- That the CLI's `contextFiles`/`dependencies` lists are complete (the agent doesn't need to read more).
- That LLMs benefit from reading the full file rather than relying on summary.
- That host agents have reliable file-read tools that won't fail silently.

### Protected By Interceptions
- "Use contextFiles from CLI output, don't assume specific file names" prevents path fabrication.
- Anti-mirror discipline (`open-spec--behavioral--anti-mirror-prompt-leak-discipline`) prevents read content from being echoed into output.
- Pause-conditions enumeration (`open-spec--behavioral--pause-conditions-enumeration`) ensures the agent stops when reads reveal contradictions ("Implementation reveals a design issue → suggest updating artifacts").

### Composes With Patterns
- `open-spec--cognitive--cli-mediated-ground-truth` — the CLI tells the agent what to read.
- `open-spec--behavioral--anti-mirror-prompt-leak-discipline` — read-but-don't-paste discipline.
- `open-spec--organizational--per-request-context-rules-injection` — `<context>` and `<rules>` come from the same JSON response that lists context files.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--read-before-write-context-loading` — same instinct, but BMAD reads workflow step files; OpenSpec reads dependency artifacts.
- **Claude Code**: `claude-code--behavioral--read-before-modify` — uniform read-before-edit rule.
- **Spec Kit**: prerequisite-script-execution checks artifact existence before allowing downstream commands; weaker than full-content read.
- The OpenSpec variant is distinctive in routing the read list through CLI-emitted JSON rather than hard-coding the dependency artifacts.

### Theory Linkage
Implements **error-theory** at architectural end — structurally prevents the "implement-without-reading-context" failure by gating writes on JSON-declared reads. Also implements **externalization-theory** at `prosthetic-cognition` end — context lives in artifacts the agent re-reads on every invocation, not in the model's memory.

## Economic Attributes
- **Cost Tier**: medium — full file reads add tokens but are bounded by the change folder size (typically 4 small artifacts).
- **When to Skip**: never; the rule applies to all write operations.
- **Tradeoff**: extra read cost in exchange for guaranteed alignment with current artifact state. Cost grows with project scale but is amortized over many turns.
