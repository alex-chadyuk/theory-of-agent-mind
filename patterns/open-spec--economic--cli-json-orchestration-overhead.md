# Pattern: CLI/JSON Orchestration Overhead as Quality Buy

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/propose.ts
- **Lines**: 43-77
- **Quote**:
> 3. **Get the artifact build order**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to get:
>    - `applyRequires`: array of artifact IDs needed before implementation (e.g., `["tasks"]`)
>    - `artifacts`: list of all artifacts with their status and dependencies
>
> 4. **Create artifacts in sequence until apply-ready**
>
>    Use the **TodoWrite tool** to track progress through the artifacts.
>
>    Loop through artifacts in dependency order...
>
>    a. **For each artifact that is `ready` (dependencies satisfied)**:
>       - Get instructions:
>         ```bash
>         openspec instructions <artifact-id> --change "<name>" --json
>         ```
>       ...
>    b. **Continue until all `applyRequires` artifacts are complete**
>       - After creating each artifact, re-run `openspec status --change "<name>" --json`
>       - Check if every artifact ID in `applyRequires` has `status: "done"`...

### Additional Occurrences
- **`OpenSpec/src/core/templates/workflows/apply-change.ts`** (similar pattern): `openspec status --json` then `openspec instructions apply --change "<name>" --json` to get the `contextFiles` map before any file read.
- **`OpenSpec/src/core/templates/workflows/verify-change.ts:30-42`**: 3 CLI calls in steps 2-3 (`openspec list --json`, `openspec status --change … --json`, `openspec instructions apply --change … --json`) before any verification logic begins.
- **`OpenSpec/src/core/templates/workflows/archive-change.ts:21-44`**: identical 2-3 CLI call pattern at the start of the skill.
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:23-47`**: per-change CLI calls — for N selected changes, it's `1 + 2N` CLI invocations just for status gathering.
- **`OpenSpec/src/core/templates/workflows/continue-change.ts`** and **`ff-change.ts`**: re-run `openspec status --json` after EVERY artifact creation in the loop to detect ready/blocked transitions.
- **`OpenSpec/docs/opsx.md`** (Information Flow section, lines 460-518): documents the JSON-contract assumption — "agents will faithfully run two CLI calls per artifact and parse the response."

## Pattern Description

Every OpenSpec workflow skill makes **2-3 CLI calls per workflow step**, each returning JSON the agent must parse before acting:

| Skill                  | CLI calls per invocation                                                          | Per-loop-iteration overhead                       |
|------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------|
| propose / ff-change    | 1 × `openspec new change` + 1 × `openspec status --json` + N × `openspec instructions <id> --json` + N × `openspec status --json` | 2 calls per artifact created (instructions + status) |
| apply-change           | 1 × `openspec status --json` + 1 × `openspec instructions apply --json`           | per-change, single shot                            |
| verify-change          | 1 × `openspec list --json` + 1 × `openspec status --json` + 1 × `openspec instructions apply --json` | per-change, single shot                            |
| archive-change         | 1 × `openspec list --json` + 1 × `openspec status --json` + delta-spec analysis  | per-change, single shot                            |
| bulk-archive-change    | 1 × `openspec list --json` + N × `openspec status --json` + N × tasks read       | scales with selection count                        |
| continue-change        | 1 × `openspec status --json` + 1 × `openspec instructions <id> --json` + 1 × `openspec status --json` (after) | 3 calls per single-artifact invocation             |

Every JSON response carries the per-request `<context>` injection (≤50KB, see `open-spec--economic--per-request-context-injection`), the schema's `instruction` field, the artifact template, and the dependency-and-unlocks metadata. The agent must parse JSON, follow the embedded directives, and write a file — and then re-query the status JSON to discover what's now ready.

The agent pays in (1) input tokens (each JSON response feeds back into the LLM context as tool output), (2) output tokens (the agent must explicitly invoke the tool with its arguments), and (3) reasoning steps (parse JSON, check fields, decide next action). The CLI pays in milliseconds; the agent pays in tokens.

## Underlying Theory

OpenSpec's CLI/JSON orchestration design encodes the belief that **fabrication is the dominant agent failure mode** for spec-driven work. The framework's prompts repeatedly say "Use contextFiles from CLI output, don't assume specific file names" (`apply-change.ts`) and "Do NOT guess or auto-select a change" (7 skills). Forcing 2-3 CLI calls per step is the structural answer to the prompt-level injunction:

- **Without CLI grounding**: the agent might guess `proposal.md` exists, write to `design.md` without checking dependencies, or fabricate the `applyRequires` set from memory.
- **With CLI grounding**: the agent *cannot* proceed without consuming a JSON response that names the actual ready artifacts, the actual file paths, the actual dependency status. The CLI is unforgeable ground truth.

The economic logic: **the agent's tokens-and-attention overhead from running 2-3 CLI calls per step is cheaper than the cost of recovering from a fabricated artifact path or a wrong dependency assumption.** OpenSpec is willing to spend agent tokens on orchestration to buy correctness.

This is the inverse of frameworks that minimize tool calls and trust the agent to remember state (Claude Code's auto-loaded CLAUDE.md). OpenSpec doesn't trust the agent to remember; it makes the agent re-derive on every step.

## Mechanism

### Structure
The pattern has three layers:
1. **Status query** (`openspec status --json`): the agent's "what's next?" — returns `{schemaName, isComplete, applyRequires, artifacts: [{id, status, missingDeps}]}`
2. **Instruction query** (`openspec instructions <id> --json`): the agent's "what does this artifact look like?" — returns `{template, instruction, context, rules, dependencies, unlocks, outputPath}`
3. **Apply context query** (`openspec instructions apply --json`): the agent's "what files do I read for implementation?" — returns `{contextFiles: {artifactId: [paths]}}`

Every workflow skill composes these three primitives. The skills repeat the patterns near-verbatim because the contract is the contract.

### Enforcement
- **Prompt-level**: every skill template explicitly enumerates the CLI calls in numbered steps, with code-fenced `bash` blocks. The agent has been trained on the pattern.
- **Structural**: the CLI is the only authoritative way to compute artifact status (filesystem-existence check via `detectCompleted` in `state.ts`). There is no in-prompt status table — the only way to know is to ask.
- **Reinforcement via repetition**: `propose.ts:75-77` says "After creating each artifact, re-run `openspec status --json`" — the loop body explicitly forbids the agent from using cached state.

### Variations
- `apply-change` makes only 2 CLI calls because implementation work doesn't create new artifacts.
- `bulk-archive-change` scales linearly with selected change count (worst case in the framework).
- The `--json` flag is mandatory — there's a human-facing `openspec status` (formatted output) that skills explicitly avoid.

## Cross-References

### Relies On Assumptions
- That the agent will faithfully run the CLI calls instead of guessing (the prompts repeatedly say "parse the JSON" — assumes the agent is compliant)
- That the CLI is fast enough that the orchestration overhead doesn't dominate wall-clock time (the project-config.ts performance note mentions ~1-3ms per command)
- That JSON parsing is reliable for the host LLM (no XML/YAML fallback, no graceful-degradation contract)

### Protected By Interceptions
- "Use contextFiles from CLI output, don't assume specific file names" (`apply-change.ts`) — anti-fabrication interception that targets the specific failure mode CLI orchestration is designed to prevent
- "context and rules are constraints for YOU, not content for the file" (multiple skills) — anti-mirror interception preventing the JSON response from being copied into the artifact

### Composes With Patterns
- `open-spec--economic--per-request-context-injection` (every CLI instructions call carries the 50KB context block; CLI-orchestration cost and per-request-context cost are linked)
- `open-spec--cognitive--cli-mediated-ground-truth` (the cognitive pattern of "always ask the CLI"; this entry quantifies its economic cost)
- `open-spec--economic--always-ask-change-selection` (CLI calls also serve the `--list` query that surfaces options to the user — orchestration cost is also user-attention cost)

### Instances Across Frameworks
- **Spec Kit** (`{SCRIPT}` and `{AGENT_SCRIPT}` templating): templates inline the script invocation but each command is a single shell call, not a multi-call orchestration loop. Lower per-step overhead.
- **BMAD** (step-file architecture): each step file IS the orchestration unit; agent reads the step file and acts. No CLI re-querying between sub-actions. Lower per-step overhead but heavier per-step prompt.
- **Claude Code** (CLAUDE.md + ambient context): minimum CLI overhead — context is loaded once and re-used. Highest trust in agent state retention; lowest per-step orchestration cost. The opposite end of the spectrum from OpenSpec.
- **Superpowers / GSD**: skill-driven, less CLI-bound. Trust in skill self-containment.

OpenSpec is the most CLI-orchestration-heavy of the analyzed frameworks. The cost is paid for by claimed correctness in dependency tracking.

### Theory Linkage
This pattern is the explicit operationalization of `externalization-theory` (cognition lives in the CLI's filesystem-derived state, not in the agent's session memory) plus `error-theory` (the dominant failure mode is fabrication; the structural answer is to make fabrication impossible by requiring CLI grounding). The framework spends tokens on compliance overhead because it believes the alternative is silent wrong-answer-generation.

## Economic Attributes
- **Cost Tier**: medium-to-high — every workflow step consumes 2-3 CLI invocations and the agent pays per-call input/output token cost plus reasoning steps. Cumulative cost scales with number of artifacts created in a session.
- **When to Skip**: Cannot be skipped at the framework level. Skill prompts explicitly mandate CLI grounding. The only "skip" is to use the CLI directly (without skills) — but then the user is the orchestrator and the framework provides no abstraction layer.
- **Tradeoff**: Gains anti-fabrication grounding (every step starts from CLI ground-truth, not agent memory), schema-resolution correctness (per-change `.openspec.yaml` schema pin is honored on every call), and uniform interface across 28 host platforms (no per-platform context-state assumptions). Sacrifices per-step token efficiency (every step pays the JSON-parse + CLI-roundtrip overhead), agent-orchestration latency (sequential CLI calls don't parallelize), and conversational fluency (the agent's "thinking" is interrupted by frequent tool-use cycles). The framework explicitly trades per-call cost for per-call certainty.
