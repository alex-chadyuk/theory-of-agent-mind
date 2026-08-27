# Pattern: Loop Until applyRequires Empty

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory (within propose/ff skills)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/propose.ts`
- **Lines**: 50-87
- **Quote**:
> 4. **Create artifacts in sequence until apply-ready**
>
>    Use the **TodoWrite tool** to track progress through the artifacts.
>
>    Loop through artifacts in dependency order (artifacts with no pending dependencies first):
>
>    a. **For each artifact that is `ready` (dependencies satisfied)**:
>       - Get instructions:
>         ```bash
>         openspec instructions <artifact-id> --change "<name>" --json
>         ```
>       …
>       - Create the artifact file using `template` as the structure
>       - Apply `context` and `rules` as constraints - but do NOT copy them into the file
>       - Show brief progress: "Created <artifact-id>"
>
>    b. **Continue until all `applyRequires` artifacts are complete**
>       - After creating each artifact, re-run `openspec status --change "<name>" --json`
>       - Check if every artifact ID in `applyRequires` has `status: "done"` in the artifacts array
>       - Stop when all `applyRequires` artifacts are done
>
>    c. **If an artifact requires user input** (unclear context):
>       - Use **AskUserQuestion tool** to clarify
>       - Then continue with creation

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/ff-change.ts:42-78` — identical loop body; ff is propose minus the `openspec new change` step.
- `OpenSpec/schemas/spec-driven/schema.yaml:148-154` — `apply.requires: [tasks]` defines the loop terminator: only `tasks` is required for apply; design and proposal are required transitively.
- `OpenSpec/src/core/templates/workflows/propose.ts:107` (guardrail): "Create ALL artifacts needed for implementation (as defined by schema's `apply.requires`)".
- `OpenSpec/src/core/templates/workflows/propose.ts:109`: "If context is critically unclear, ask the user - but prefer making reasonable decisions to keep momentum" — momentum bias.

## Pattern Description

The `propose` and `ff` skills implement a **loop-until-terminal-condition** pattern for batch artifact creation. The loop body is:

1. Re-query CLI for current status.
2. If every artifact in `applyRequires` is `done`, exit.
3. Otherwise, pick the first `ready` artifact, fetch its instructions, read its dependencies, create it.
4. Re-query and repeat.

The terminal condition is *not* "all artifacts done" but **"all `applyRequires` artifacts done"**. This is significant because the schema may declare optional artifacts (e.g., design.md is technically optional in the default `spec-driven` schema; it's required for tasks via the `requires: [specs, design]` edge but not directly named in `apply.requires`). The loop terminates when the implementation prerequisites are met, even if some non-required artifacts remain blocked or skipped.

The pattern composes three behavioral rules:

- **Re-query between iterations** — state is recomputed by the CLI, not tracked in agent memory.
- **TodoWrite for visibility** — user sees a live progress indicator during the loop.
- **Momentum bias on uncertainty** — "prefer making reasonable decisions to keep momentum" rather than asking the user mid-loop, except when context is critically unclear.

## Underlying Theory

This is the *opposite-end* skill to `continue`: it accepts the cost of multi-artifact-per-turn output in exchange for completion velocity. The framework offers both because they suit different use cases:

- **Loop is right when** the change is well-scoped, the user has approved the direction, and the user wants to review at the end (one review event).
- **Single-step (`continue`) is right when** the change has unknowns, each artifact warrants per-step approval, or the user is learning the workflow.

The loop's "until applyRequires" terminator encodes the framework's belief that **apply readiness is the natural gate**, not "schema completion". In the spec-driven schema, this means tasks.md must exist (because `apply.requires: [tasks]`), which transitively requires specs and design (because tasks `requires: [specs, design]`), which transitively requires proposal. So the loop produces the full chain when `apply.requires` is `[tasks]`. But for a hypothetical schema where `apply.requires` is `[proposal]`, the loop would stop after one artifact — and the framework would consider that correct.

The TodoWrite integration is a **side-channel for user visibility during long agent operations**. It exists because LLMs in long loops can produce confusing or absent progress signals; explicit progress tracking via the host's TodoWrite tool externalizes state.

The momentum-bias rule ("prefer making reasonable decisions to keep momentum") is a deliberate tilt against the agent over-asking. The default in OpenSpec is `always-ask-selection` for *change* selection and *user-described intent*, but for sub-decisions within an approved change ("which database does this proposal imply?"), the agent should decide and let the user review the artifact. Pausing within the loop is reserved for `critically unclear` context.

## Mechanism

### Structure
1. Optionally create change directory (propose) or skip (ff if change exists).
2. Initial `openspec status --change "<name>" --json` → obtain `applyRequires` and `artifacts`.
3. TodoWrite tool: register the artifacts in `applyRequires` (transitively) as todos.
4. Loop:
   - Compute `ready` set from current status.
   - Pick first `ready` artifact.
   - `openspec instructions <id> --change "<name>" --json` → get template, deps, context, rules, outputPath.
   - Read deps, write artifact at outputPath.
   - Mark TodoWrite item done.
   - Re-run status.
   - Check loop terminator: every `applyRequires` artifact has `status: "done"`.
5. Final `openspec status --change "<name>"` and prompt user to invoke `/opsx:apply`.

### Enforcement
- **Prompt** — explicit "Continue until all `applyRequires` artifacts are complete" with re-query instruction.
- **TodoWrite** — uses host's TodoWrite tool for progress externalization (assumed available in target host agent).
- **Re-query** — "After creating each artifact, re-run `openspec status --change "<name>" --json`" prevents stale-state premature termination.
- **Verification** — `ff-change.ts:102` "Verify each artifact file exists after writing before proceeding to next".
- **Anti-skip** — guardrail "Create ALL artifacts needed for implementation (as defined by schema's `apply.requires`)".

### Variations
- **`propose` variant** — includes `openspec new change "<name>"` step before the loop. Default in `core` profile.
- **`ff-change` variant** — assumes change already exists; otherwise identical loop body. Expanded profile only.
- **Sub-loop branch** — when an artifact "requires user input (unclear context)", agent uses AskUserQuestion mid-loop, then continues. This is the calibrated escape hatch from momentum bias.
- **Already-exists branch** — `propose.ts:111` "If a change with that name already exists, ask if user wants to continue it or create a new one".

## Cross-References

### Relies On Assumptions
- That host agents provide a TodoWrite tool (Claude Code-shaped capability).
- That re-querying CLI between iterations is cheap (the graph rebuild is O(V+E) on a tiny graph).
- That LLMs can sustain quality across multi-artifact turns when each is isolated by re-query and dependency-read.

### Protected By Interceptions
- Anti-mirror discipline (`open-spec--behavioral--anti-mirror-prompt-leak-discipline`) ensures `<context>` and `<rules>` aren't echoed.
- "If context is critically unclear, ask the user - but prefer making reasonable decisions to keep momentum" prevents ping-pong asking.
- TodoWrite externalizes progress so the agent can recover focus mid-loop.

### Composes With Patterns
- `open-spec--cognitive--cli-mediated-ground-truth` — re-query is CLI-mediated.
- `open-spec--cognitive--topological-order-reasoning` — `ready` selection per iteration is DAG-driven.
- `open-spec--behavioral--read-context-then-implement` — read deps before each write.
- `open-spec--behavioral--anti-mirror-prompt-leak-discipline` — context handling rule.

### Instances Across Frameworks
- **Spec Kit**: implement command's "phase by phase" progression is a similar loop, but Spec Kit has stricter phase boundaries.
- **GSD**: plan-check-replan-loop iterates over a plan but with explicit verify-after-each.
- **BMAD**: continuous-execution-anti-pause (`bmad--behavioral--continuous-execution-anti-pause`) is a closer cousin — momentum-biased iteration — but BMAD's loop is checkpoint-gated, not terminator-gated.
- The `applyRequires` terminator with re-query is OpenSpec-distinctive among analyzed frameworks.

### Theory Linkage
Implements **autonomy-theory** at the graduated-autonomy end — momentum bias permits agent decision-making within an approved scope. Also implements **error-theory** at architectural end — re-query between iterations prevents stale-state cascade errors.

## Economic Attributes
- **Cost Tier**: medium-high — N CLI roundtrips, N reads of dependencies, N writes; for default schema, N=4.
- **When to Skip**: use `continue` (single-step) when per-artifact review is desired; use `new` when only the first instructions are needed.
- **Tradeoff**: completion velocity (single user invocation produces apply-ready state) at the cost of less per-artifact review. The framework offsets this by making `propose` the default `core` profile entry point — implicitly betting that review-at-the-end is the majority preference.
