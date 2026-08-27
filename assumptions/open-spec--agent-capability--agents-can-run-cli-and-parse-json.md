# Assumption: Agents Can Reliably Run a CLI and Parse Its JSON Output

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/continue-change.ts
- **Lines**: 33-41
- **Quote**:
> 2. **Check current status**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to understand current state. The response includes:
>    - `schemaName`: The workflow schema being used (e.g., "spec-driven")
>    - `artifacts`: Array of artifacts with their status ("done", "ready", "blocked")
>    - `isComplete`: Boolean indicating if all artifacts are complete

### Supporting Evidence
- **File**: src/core/templates/workflows/propose.ts, lines 43-50 — same pattern: shell-out to `openspec status --change "<name>" --json`, then "Parse the JSON to get: `applyRequires`: array of artifact IDs ... `artifacts`: list of all artifacts with their status and dependencies".
- **File**: src/core/templates/workflows/apply-change.ts, lines 36-46 — `openspec instructions apply --change "<name>" --json`, with the agent expected to handle a `contextFiles` map plus dynamic states (`blocked`, `all_done`).
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 21-23 — `openspec list --json`. Every workflow file gates its first action on a JSON-emitting CLI call.
- **File**: src/core/artifact-graph/instruction-loader.ts, lines 322-368 — the `formatChangeStatus` function builds the structured `ChangeStatus` object that the CLI emits as JSON. This is the only "source of truth" the skills consult; there is no fallback path that reads files directly without the CLI.
- **File**: docs/opsx.md (per Phase 1 framework report) — "Information Flow" section diagrams the JSON-contract assumption that agents will faithfully run two CLI calls per artifact and parse the response.

## The Assumption

OpenSpec's entire orchestration model assumes agents can (1) reliably execute a shell command (`openspec status`, `openspec instructions`, `openspec list`, `openspec new change`), (2) capture its `--json` output, and (3) parse that JSON to drive their next action. There is no fallback for agents that cannot shell out, no parallel rendering of state in a Markdown file the agent could read, and no in-prompt embedding of the artifact graph. The `--json` channel between CLI and skill is the unilateral source of truth for what's "ready", "blocked", "done", and what the next instruction is.

## Why This Is an Assumption

It is a behavioral and platform assumption that turns OpenSpec into a CLI-tethered framework. Many older agent frameworks (BMAD, Claude Code skills) avoid shell-outs by inlining state into Markdown files the agent reads directly. OpenSpec rejects that approach in favor of dynamic JSON, betting that:
1. The host platform exposes a working shell tool (`Bash`, terminal access).
2. The agent will not paraphrase or summarize JSON instead of parsing it.
3. The agent will faithfully re-run `openspec status --json` after each step, instead of caching a stale view.
A framework making the opposite assumption would emit a static, declarative artifact (e.g., a generated `STATE.md`) and leave shell access optional.

## Implications

This shapes OpenSpec's architecture in several ways. First, every workflow skill is essentially a thin wrapper around two CLI calls (`status` then `instructions`), making the skills small and the CLI large (`src/commands/workflow/instructions.ts` is 14 KB). Second, OpenSpec inherits whatever capability the host platform provides — agents without reliable shell access (some IDE extensions, skills-only tools like Forge/Kimi/Trae) cannot drive the workflow even though OpenSpec emits skills for them. Third, agent failure modes shift: instead of "agent invented file paths", the failure becomes "agent fabricated JSON it didn't actually receive" — an issue OpenSpec partially addresses with the `apply-change.ts` guardrail "Use contextFiles from CLI output, don't assume specific file names" (line 150).

## Dependencies and Conflicts

### Depends On
- The host platform exposes a Bash/shell tool that survives across workflow steps.
- Agents will quote-and-parse JSON rather than paraphrase it.
- The CLI is installed, on PATH, and matches the version the skills were generated for (`openspec update` is the user's responsibility).

### Conflicts With
- BMAD's "JIT context via static markdown step files" model — opposite direction (file-based state vs CLI-emitted JSON).
- Claude Code skills' "skills are self-contained markdown" stance.
- Tools where command surfaces are skills-only (Forge Code, Kimi CLI, Trae) — those install only the SKILL.md but inherit shell access from the host agent, which is not guaranteed.

### Related Patterns
- JSON-mediated context handoff (per-artifact `--json` queries replace inlined state)
- Re-query-after-each-step pattern (skills re-run `status --json` between iterations)
- Filesystem-as-state-machine pattern (the JSON is computed from file existence, not stored)

### Related Interceptions
- "Use contextFiles from CLI output, don't assume specific file names" (apply-change.ts:150) — anti-fabrication interception that protects this assumption.

### Theory Linkage
- Likely supports an Externalization Theory positioned toward `prosthetic-cognition`: the artifact graph is reified outside the model, recomputed on demand by the CLI, and only thin slices are loaded into the prompt.
- Also feeds into a Compliance Theory positioned toward `structure-based`: the CLI's JSON contract is a structural constraint that channels agent behavior, not a persuasive instruction.
