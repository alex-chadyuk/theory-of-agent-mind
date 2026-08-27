# Pattern: Asymmetric Rigor — Schema Hard, Process Fluid

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: docs/concepts.md
- **Lines**: 584-586
- **Quote**:
> **Dependencies are enablers, not gates.** They show what's possible to create, not what you must create next. You can skip design if you don't need it. You can create specs before or after design — both depend only on proposal.

### Additional Occurrences
- **`OpenSpec/schemas/spec-driven/schema.yaml:50-52`** (rigid format): "**CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently."
- **`OpenSpec/src/core/validation/validator.ts`** (Zod schema validators) and **`OpenSpec/src/core/schemas/{base,change,spec}.schema.ts`** — full Zod validation pipeline; `openspec validate` and archive both call it; failures are HARD (exit code, blocking).
- **`OpenSpec/src/core/parsers/requirement-blocks.ts`** + **`markdown-parser.ts`** + **`spec-structure.ts`**: custom markdown grammar with `findMainSpecStructureIssues`, hidden-requirement detection inside fenced code blocks, duplicate-header detection. Heavy parser machinery.
- **`OpenSpec/docs/workflows.md:25-27`** (fluid process): "**Actions, not phases** - Commands are things you can do, not stages you're stuck in. **Dependencies are enablers** - They show what's possible, not what's required next."
- **`OpenSpec/docs/workflows.md:277`**: "Verify won't block archive."
- **`OpenSpec/docs/workflows.md:305`**: "Archive will prompt if specs aren't synced. It won't block on incomplete tasks, but it will warn you."
- **`OpenSpec/src/core/templates/workflows/explore.ts:13-17`**: "**This is a stance, not a workflow.** There are no fixed steps, no required sequence, no mandatory outputs."

## Pattern Description

OpenSpec invests **heavily** in the *artifact format* layer and **lightly** in the *process* layer. The asymmetry is deliberate and consistent:

| Layer                        | Investment                                                                      | Enforcement     |
|------------------------------|----------------------------------------------------------------------------------|-----------------|
| Markdown grammar             | Zod schemas + custom parser + structural checks (hidden requirements, dup headers, scenario hashtag count) | HARD: validate fails, archive blocks |
| Schema definition (`schema.yaml`) | 4 artifacts × multi-paragraph `instruction:` blocks; per-artifact `requires:` DAG | HARD: graph engine resolves ready/blocked deterministically |
| Per-change schema pin (`.openspec.yaml`) | YAML metadata + resolution chain (CLI flag > change file > project config > built-in) | HARD: schema cannot drift mid-change |
| Workflow ordering            | "Dependencies are enablers, not gates"; user can skip design                    | SOFT: enabling-only DAG, no enforcement of phase order |
| Verification                 | 8-step three-dimension audit (verify-change skill)                              | SOFT: non-blocking, in expanded profile only |
| Archive                      | warn on incomplete artifacts/tasks                                              | SOFT: confirm-and-proceed |
| Explore                      | "no fixed steps, no required sequence, no mandatory outputs"                    | NONE: stance only |

The framework's **prescriptive teeth bite at the artifact format layer**, where deterministic validation is possible. They **release at the process layer**, where validation would be subjective and would force the user into ceremony OpenSpec explicitly disclaims (vs. Spec Kit's "thorough but heavyweight"; per `README.md:136`).

## Underlying Theory

OpenSpec's asymmetry expresses two beliefs:

1. **Format discipline is cheap (deterministic), process discipline is expensive (subjective).** A scenario header is either `####` or it isn't — Zod can decide. Whether the user "should" have written a design.md before tasks.md is a judgment call dependent on the change's complexity, the team's habits, and the host platform's conventions. The framework can encode the deterministic discipline at low cost (Zod schemas + custom parser are written once, applied automatically) but can only *suggest* the process discipline (prompt text, soft warnings, opt-in skills).

2. **Format failures are silent and high-cost; process variations are visible and low-cost.** A `###` scenario instead of `####` "fails silently" (`schema.yaml:51`) — the parser can't see it, archive proceeds, the spec is corrupted. By contrast, a user who skips design.md is *visibly* skipping design.md — they see what they're doing. Format errors propagate; process variations are self-evident. The framework spends rigor where errors hide, not where errors are obvious.

This division is the operational meaning of "fluid not rigid · easy not complex" — the slogans don't mean *zero rigor*, they mean *rigor concentrated where it pays for itself in deterministic enforcement value*.

## Mechanism

### Structure
**Investment-heavy (format) layer:**
1. `schemas/spec-driven/schema.yaml` defines 4 artifacts + apply phase, with multi-paragraph `instruction:` per artifact
2. `src/core/schemas/{base,change,spec}.schema.ts` Zod schemas validate at parse time
3. `src/core/parsers/{change-parser,markdown-parser,requirement-blocks,spec-structure}.ts` custom parsers enforce structural invariants
4. `src/core/validation/validator.ts` (17KB) ties it all together; called by `openspec validate` and `archive`
5. `.openspec.yaml` per-change file pins schema + creation date; consulted by `resolveSchemaForChange`

**Investment-light (process) layer:**
1. The workflow templates have ordered steps but no enforcement that step N completes before step N+1
2. Verify is non-blocking (`workflows.md:277`)
3. Archive only warns (`workflows.md:305`, `archive-change.ts:111`)
4. Explore is "a stance, not a workflow" (`explore.ts:17`)
5. The `apply-change.ts` Pause-conditions list is enumerated but unenforced (`apply-change.ts:75-82`)

### Enforcement
- **Format layer**: enforcement is *automatic*. Zod's `safeParse` runs at every read; `validator.ts` runs at archive; the parser flags hidden requirements in fenced code blocks (1.3.1).
- **Process layer**: enforcement is *advisory*. Skill prompts use NEVER/ALWAYS language but the framework cannot verify compliance.

### Variations
- The format layer has **versioning** (`schema.yaml:2: version: 1`), suggesting the format can evolve in disciplined breaking ways.
- The process layer has **profiles** (`core` vs `custom`) — process rigor is install-time tunable, but format rigor is hardcoded.
- Community schemas (`docs/customization.md#community-schemas`) can fork the format layer with their own Zod-validated grammar; the process layer is universally fluid regardless of schema.

## Cross-References

### Relies On Assumptions
- That deterministic validation captures the failure modes worth catching at low cost; probabilistic process discipline either isn't worth catching or can't be caught structurally
- That users will accept structural strictness in exchange for process flexibility (the "lightweight" experience comes from the process layer, not the format layer)
- That the markdown grammar is stable enough to invest heavily in parsing (versioning the schema is the answer to format evolution)

### Protected By Interceptions
- "**CRITICAL**: Scenarios MUST use exactly 4 hashtags … will fail silently" (`schema.yaml:51`) — format-level interception with deterministic teeth
- "Common pitfall: Using MODIFIED with partial content loses detail at archive time. If adding new concerns without changing existing behavior, use ADDED instead." (`schema.yaml:60-61`) — format-level cognitive guardrail

### Composes With Patterns
- `open-spec--economic--non-blocking-verify-investment` (verify produces format-aware findings but uses no format-layer enforcement to gate archive)
- `open-spec--economic--profile-tunable-workflow-set` (process-layer rigor is tunable; format-layer rigor is fixed)
- `open-spec--economic--bulk-archive-agentic-resolution-spend` (the one place process discipline rises to investment level — but driven by format-layer correctness needs, not process-correctness ceremony)

### Instances Across Frameworks
- **Spec Kit** (constitution check, NEEDS CLARIFICATION cap, multi-iteration validation loops): symmetric — invests heavily in *both* format AND process. Spec Kit's checkbox completeness is a process gate; OpenSpec wouldn't ship that.
- **BMAD** (frozen-after-approval tags, HALT conditions, micro-step files): heavy process layer — micro-step files are the process. OpenSpec would consider this overkill.
- **Claude Code** (mode prompts as system fragments, hard floor / configurable ceiling): asymmetric in a different direction — invests in *autonomy* layer (modes), light on *artifact format* layer.
- **Superpowers / GSD** (TDD enforcement, red-green discipline): heavy process layer with hard gates around correctness. Opposite end.

OpenSpec is the most format-heavy / process-light of the analyzed frameworks. The asymmetry is its identity.

### Theory Linkage
This is the operational meaning of OpenSpec's `compliance-theory`: structure-based at the artifact layer (where Zod can enforce), persuasion-based at the process layer (where prompts ask nicely). The framework knows it cannot programmatically verify "did the user think hard enough" but it can programmatically verify "is this scenario header `####`."

## Economic Attributes
- **Cost Tier**: high (format layer — Zod + custom parser + 17KB validator, written once and amortized across every project), low (process layer — prompts are advisory and can be ignored)
- **When to Skip**: Format rigor cannot be skipped (it runs automatically on every parse and archive). Process rigor is opt-in via profile choice — `core` profile installs only the process-light skills (propose/explore/apply/sync/archive); `custom` adds the more process-rigorous ones (verify, bulk-archive, onboard).
- **Tradeoff**: Gains deterministic format correctness (silent-failure modes are caught by parser, not by humans) plus "lightweight" process UX (no phase-gate ceremony, user controls workflow tempo). Sacrifices process-correctness floor (a user who skips design can ship; a user who runs apply before specs done can also ship). The framework's claim is that this asymmetry matches reality: format failures are sneaky, process choices are obvious, and the cost-effective place to spend rigor is on the sneaky ones.
