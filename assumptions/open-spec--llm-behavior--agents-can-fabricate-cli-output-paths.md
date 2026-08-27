# Assumption: Agents Will Fabricate File Paths When Not Forced to Use CLI Output

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/apply-change.ts
- **Lines**: 142-150
- **Quote**:
> **Guardrails**
> - Keep going through tasks until done or blocked
> - Always read context files before starting (from the apply instructions output)
> - If task is ambiguous, pause and ask before implementing
> - If implementation reveals issues, pause and suggest artifact updates
> - Keep code changes minimal and scoped to each task
> - Update task checkbox immediately after completing each task
> - Pause on errors, blockers, or unclear requirements - don't guess
> - Use contextFiles from CLI output, don't assume specific file names

### Supporting Evidence
- **File**: src/core/templates/workflows/apply-change.ts, lines 299-307 — same guardrail block in the slash-command body, ending with the same: "Use contextFiles from CLI output, don't assume specific file names".
- **File**: src/core/templates/workflows/apply-change.ts, lines 53-58 — the structural complement: "Read every file path listed under `contextFiles` from the apply instructions output. The files depend on the schema being used: spec-driven: proposal, specs, design, tasks / Other schemas: follow the contextFiles from CLI output."
- **File**: src/core/templates/workflows/continue-change.ts, lines 65, 113 — "outputPath: Where to write the artifact" + "Verify the artifact file exists after writing before marking progress" — anti-fabrication pattern complementing the same assumption (don't invent the path; use the CLI's; verify after).
- **File**: src/core/templates/workflows/verify-change.ts, lines 38-43 — "openspec instructions apply --change '<name>' --json / This returns the change directory and `contextFiles` (artifact ID -> array of concrete file paths). Read all available artifacts from `contextFiles`."

## The Assumption

OpenSpec assumes LLMs, when given a task that involves "read the proposal", "read the design", "write the spec", will reach for hard-coded conventional paths (`openspec/changes/<name>/proposal.md`, `design.md`) instead of the actual paths returned by the CLI. The framework explicitly forbids this guess: "don't assume specific file names." The structural complement — emitting `contextFiles` as an artifact-id-to-path map in the JSON contract — is what makes the prohibition usable. Without the JSON map, the agent would have nowhere to look up the right paths.

## Why This Is an Assumption

This is a behavioral claim about LLM hallucination at the file-path level: that pattern-completion ("specs typically live at `openspec/specs/<name>/spec.md`") will trump per-instance instruction unless explicitly redirected. A framework that disbelieved this would simply hard-code the conventional paths in the prompt, no anti-fabrication caveat needed. OpenSpec's investment in (a) emitting `contextFiles` from the CLI, (b) per-skill repetition of the warning, and (c) post-write file-existence verification (continue-change.ts:115) suggests that path-fabrication is observed often enough to warrant a layered defense.

## Implications

The pattern has cascading effects on schema design. (1) **Schemas can use arbitrary paths.** Because contextFiles is the source of truth, custom schemas (e.g., the documented `superpowers-bridge` community schema) can place artifacts in non-standard paths without breaking apply/verify — *if* the agent obeys the no-fabrication rule. (2) **The artifact-id-to-path map is the contract.** This is a non-trivial design choice: instead of agents using paths directly, they use *artifact IDs* in the prompt and look up paths in JSON. It is a level of indirection specifically introduced because direct path use was unreliable. (3) **The JSON contract is the only source of truth.** Combined with `apply-change.ts:53-58`'s "Read every file path listed under contextFiles", the framework ensures that schema-level path conventions (e.g., `specs/**/*.md` glob) are surfaced through the CLI rather than hard-coded into prompts. (4) **Verify-change inherits the same path-discipline.** When verify reads contextFiles to "Read all available artifacts," it is leveraging the same anti-fabrication channel as apply.

## Dependencies and Conflicts

### Depends On
- The CLI accurately emits contextFiles for every artifact in the schema.
- The agent actually reads contextFiles (and doesn't paraphrase the JSON, dropping the paths).
- The host platform allows the agent to read files at arbitrary paths returned by the CLI.

### Conflicts With
- Frameworks that hard-code paths in prompts and trust the agent (BMAD does this for `docs/`-rooted artifacts).
- spec-kit's path conventions which are baked into the prompt (`/specs/<feature>/spec.md` is hard-coded).
- Stateless agent designs where the CLI doesn't return paths because the agent computes them.

### Related Patterns
- Artifact-id-as-handle pattern (agent works with IDs; CLI maps them to paths)
- Verify-after-write pattern (continue-change.ts:115)
- JSON-mediated path discovery (every workflow uses `contextFiles` or `outputPath` from JSON)

### Related Interceptions
- "Use contextFiles from CLI output, don't assume specific file names" (apply-change.ts:150, 307) — explicit anti-fabrication interception.
- "Verify the artifact file exists after writing before marking progress" (continue-change.ts:115) — post-write existence check guards against silent path drift.

### Theory Linkage
- Likely supports an Error Theory positioned toward `psychological` for path-fabrication specifically: pattern-completion bias, not architectural memory failure.
- Connects to an Externalization Theory toward `prosthetic-cognition`: paths live in the CLI's output, not in the agent's head — explicit cognitive offloading to defend against the failure mode.
- Reinforces a Compliance Theory toward `structure-based`: the indirection (artifact IDs + JSON map) is structural defense, not just instruction.
