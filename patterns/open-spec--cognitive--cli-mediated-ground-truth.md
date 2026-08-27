# Pattern: CLI-Mediated Ground Truth

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/apply-change.ts`
- **Lines**: 28-47
- **Quote**:
> 2. **Check status to understand the schema**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to understand:
>    - `schemaName`: The workflow being used (e.g., "spec-driven")
>    - Which artifact contains the tasks (typically "tasks" for spec-driven, check status for others)
>
> 3. **Get apply instructions**
>    ```bash
>    openspec instructions apply --change "<name>" --json
>    ```
>    This returns:
>    - `contextFiles`: artifact ID -> array of concrete file paths (varies by schema...)

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/continue-change.ts:33-41` — same `openspec status --change "<name>" --json` pattern at the start of every continue invocation.
- `OpenSpec/src/core/templates/workflows/propose.ts:43-77` — re-runs `openspec status --change` after creating each artifact rather than tracking state internally.
- `OpenSpec/src/core/templates/workflows/ff-change.ts:34-78` — identical re-query loop.
- `OpenSpec/src/core/templates/workflows/verify-change.ts:29-43` — `openspec status --change` then `openspec instructions apply --change` to obtain the `contextFiles` map.
- `OpenSpec/src/core/templates/workflows/archive-change.ts:30-35` — archive checks completion via `openspec status --change "<name>" --json`.
- `OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:36-49` — multi-change validation done by iterating `openspec status` and reading `tasks.md` directly.
- `OpenSpec/src/core/templates/workflows/apply-change.ts:150` (guardrail): "Use contextFiles from CLI output, don't assume specific file names".

## Pattern Description

Every OpenSpec workflow skill is required to derive its mental model of the world by **calling the CLI** rather than by inferring state from chat history, prior tool results, or memorized filesystem layouts. Two CLI calls form the canonical pair:

1. `openspec status --change "<name>" --json` — returns `{ schemaName, isComplete, applyRequires, artifacts: [{id, status: done|ready|blocked, missingDeps}] }`. This is the agent's only sanctioned source for "what artifacts exist, what's ready, what's blocked".
2. `openspec instructions <id-or-apply> --change "<name>" --json` — returns `{ template, instruction, context, rules, dependencies, unlocks, outputPath, contextFiles }`. This is the agent's only sanctioned source for "what file to write, what to read first, what the schema says about this artifact".

Skills are written as JSON-parsing programs over these two calls. They never hard-code paths like `proposal.md` or assume the artifact list — they use `contextFiles[artifactId]` and `outputPath` from the CLI response. The CLI is treated as an **external oracle**: the agent's beliefs about workflow state are corrected, not generated, by reasoning.

## Underlying Theory

OpenSpec believes agents fail when "requirements live only in chat history" (`README.md`) — that is, when the agent is the source of truth for project state. This pattern is the structural defense: by routing every workflow decision through a CLI that recomputes state from the filesystem on each call, the agent loses the *option* of confabulating state. There is no "I think tasks.md is at step 3"; there is only "the JSON says `tasks` is `done`."

The theory predicts three failure modes the pattern blocks:
- **Stale-state hallucination** — agent remembers a previous turn's state instead of querying current state.
- **Path fabrication** — agent guesses `proposal.md` lives at a hard-coded path when a custom schema may put it elsewhere (apply-change.ts:150 names this directly).
- **Schema confusion** — agent assumes spec-driven artifact IDs when running on a custom schema, by ignoring `schemaName` in the response.

The pattern also enables schema agnosticism: because skills only know JSON keys, third-party schemas (`superpowers-bridge`, future `openspec schema fork`) can ship without changing skill code. The CLI is a stable contract; the filesystem layout behind it is not.

## Mechanism

### Structure
1. Skill receives an invocation (often with a change name argument).
2. Skill calls `openspec status --change "<name>" --json`, parses JSON.
3. Skill conditions every subsequent decision on the parsed JSON (which artifact is `ready`, which is `done`, which is `blocked`, what the `schemaName` is).
4. Before doing per-artifact work, skill calls `openspec instructions <id> --change "<name>" --json` and uses `outputPath`, `contextFiles`, `template`, `instruction`, `context`, `rules`, `dependencies`, `unlocks`.
5. After mutating any state (writing a file), skill **re-queries** the CLI rather than mutating its in-memory model (`propose.ts:75-77`, `ff-change.ts:66-68`).

### Enforcement
- Prompt-level: every workflow file repeats the JSON parse instructions verbatim (`apply-change.ts`, `continue-change.ts`, `propose.ts`, `ff-change.ts`, `verify-change.ts`, `archive-change.ts`, `bulk-archive-change.ts`).
- Architectural: the artifact-graph engine (`src/core/artifact-graph/state.ts:14-29`) recomputes the completed set from filesystem existence on every CLI call, so the agent literally cannot query a stale snapshot.
- Cross-cut: `apply-change.ts:150` ("Use contextFiles from CLI output, don't assume specific file names") generalizes the pattern as a guardrail.

### Variations
- **Loop variant** — `propose`, `ff-change`: re-query after each artifact creation to discover newly `ready` items.
- **One-shot variant** — `continue-change`, `apply-change`: query once at the top, act on first `ready` artifact, STOP.
- **Multi-change variant** — `bulk-archive-change`: iterate `status` for each selected change, build a status table, then act.
- **Dual-query variant** — `verify-change`, `apply-change`: status (for schema/state) + `instructions apply` (for `contextFiles` map).
- **Read-only variant** — `explore.ts:86-89`: starts with `openspec list --json` only, never writes.

## Cross-References

### Relies On Assumptions
- That agents will faithfully execute multi-step CLI orchestration (`docs/opsx.md` "Information Flow" section).
- That JSON output is more reliably parsable by LLMs than human-formatted CLI output.
- That filesystem state is cheap to recompute on each call (the graph is rebuilt every invocation; see `state.ts:14`).

### Protected By Interceptions
- `apply-change.ts:150` "Use contextFiles from CLI output, don't assume specific file names" — anti-fabrication guardrail.
- `continue-change.ts:117-119` and `propose.ts:102-104` — anti-mirror discipline (don't copy `<context>`/`<rules>` back into output) — a related interception protecting the JSON-mediated handoff from being polluted.

### Composes With Patterns
- `open-spec--cognitive--topological-order-reasoning` — the JSON `status` response IS the topo-sort result.
- `open-spec--organizational--filesystem-is-state` — the CLI's truth comes from filesystem existence checks.
- `open-spec--organizational--json-contract-skill-cli-coupling` — the binding contract that makes this pattern work.
- `open-spec--behavioral--loop-until-apply-ready` — repeated re-query is the loop terminator.

### Instances Across Frameworks
- **Spec Kit**: prerequisite-script-execution (e.g., `--require-tasks`) is similar in spirit — scripts verify state instead of trusting agent — but Spec Kit's scripts are mostly file existence guards, not a structured JSON oracle.
- **BMAD**: step-file architecture also externalizes state (frontmatter `stepsCompleted`), but the agent reads files directly rather than calling a query CLI.
- **Claude Code**: tool restriction (Explore agents have no Edit/Write) is structural, not query-based; OpenSpec is unique among analyzed frameworks in routing nearly all workflow cognition through a JSON-emitting CLI.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: the canonical state lives outside the model and is retrieved via a typed JSON interface. Distinct from BMAD's "context-as-control-flow" (state in step files) and Claude Code's "context-as-prompt" (state in system reminders). Also serves **error-theory** by treating "agent confabulates state" as the primary failure mode and structurally eliminating its surface area.

## Economic Attributes
- **Cost Tier**: medium — every artifact creation costs at least two CLI roundtrips (`status` + `instructions`), plus another after writing.
- **When to Skip**: never; this is the framework's central architectural commitment. Even `explore.ts` (the most permissive skill) opens with `openspec list --json`.
- **Tradeoff**: extra CLI calls and JSON parsing in exchange for stale-state immunity and schema-agnostic skills. The cost rises with re-query loops (`propose`, `ff`) but is bounded by the small artifact-graph size.
