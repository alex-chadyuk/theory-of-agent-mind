# Pattern: STOP After One Artifact (Single-Step Rate Limiting)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory (within new/continue skills)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/continue-change.ts`
- **Lines**: 67-73, 110-119
- **Quote**:
> - **Create the artifact file**:
>   - Read any completed dependency files for context
>   - Use `template` as the structure - fill in its sections
>   - Apply `context` and `rules` as constraints when writing - but do NOT copy them into the file
>   - Write to the output path specified in instructions
> - Show what was created and what's now unlocked
> - STOP after creating ONE artifact
>
> …
>
> **Guardrails**
> - Create ONE artifact per invocation
> - Always read dependency artifacts before creating a new one
> - Never skip artifacts or create out of order
> - If context is unclear, ask the user before creating
> - Verify the artifact file exists after writing before marking progress
> - Use the schema's artifact sequence, don't assume specific artifact names

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/new-change.ts:59-75` — Step 6 of the new skill: "**STOP and wait for user direction**", with guardrails "Do NOT create any artifacts yet - just show the instructions / Do NOT advance beyond showing the first artifact template".
- `OpenSpec/src/core/templates/workflows/continue-change.ts:46-51` — completion branch: "Show final status… STOP" — explicit termination.
- Contrast with `propose.ts` and `ff-change.ts` which deliberately do NOT have this guardrail; they loop until `applyRequires` is satisfied.

## Pattern Description

The `continue` and `new` skills enforce a hard "one artifact per invocation" rate limit. The skill is allowed to create *exactly* one artifact (continue) or zero artifacts (new — only shows the first artifact's instructions) per CLI invocation. After the artifact is created (or instructions are displayed), the skill **terminates** explicitly with `STOP after creating ONE artifact` / `STOP and wait for user direction`.

The behavioral rule is sharper than the simpler "make incremental progress" advice. It requires:

- **Single creation** — the skill picks the first `ready` artifact, creates it, and stops, even if the next artifact is also `ready` after that creation.
- **Forced re-invocation** — if the user wants the next artifact, they must invoke the skill again (`/opsx:continue`) or use a different skill (`/opsx:ff` for the loop variant).
- **Explicit termination** — the prompt uses the keyword `STOP` to mark the end-point, not just an implicit "done".
- **No look-ahead** — the agent doesn't preview, draft, or pre-commit to subsequent artifacts.

## Underlying Theory

OpenSpec offers two structurally distinct skills for the same use case (multi-artifact creation): `continue` (one-at-a-time) and `ff` (fast-forward all-at-once). The existence of two parallel skills indicates a deliberate **economic split**: the framework believes some users/changes warrant per-step user review and some don't.

The `continue` skill encodes the per-step review theory:

1. **Quality bottleneck** — drafting four artifacts in a single turn produces increasing quality decay; each artifact gets less attention than the last as the context fills.
2. **User bandwidth match** — single-artifact output sized to a single review session ("read the proposal, accept or revise, then continue") matches the user's natural review rhythm.
3. **Recovery surface** — if the agent gets the proposal wrong, the user catches it before the spec/design/tasks are built on top. Stopping after one limits blast radius.
4. **Forced reflection** — by requiring re-invocation, the user gets a moment between artifacts to internalize what was created and decide if the direction is still right.

The complementary `ff` skill encodes the opposite theory (described in `loop-until-apply-ready` — agent drafts everything, user reviews at the end). The framework leaves the choice to the user/profile, not to itself.

The `STOP` keyword is calibrated against LLM tendency to "be helpful" by continuing past the requested boundary. It's an explicit anti-overshoot signal in the same family as Claude Code's "do not stop unless it's for [AskUserQuestion] or [ExitPlanMode]".

## Mechanism

### Structure
1. Skill calls `openspec status --change "<name>" --json` to get artifact states.
2. Branches:
   - All done → congratulate, suggest archive, STOP.
   - Some ready → pick FIRST `ready` artifact (deterministic via `.sort()` in `getNextArtifacts`), create it, STOP.
   - All blocked → unusual state, advise diagnostic, STOP.
3. After creation, show progress (`openspec status --change "<name>"`).
4. Prompt: "Want to continue? Just ask me to continue or tell me what to do next."
5. The skill must not pick a second artifact in the same invocation.

### Enforcement
- **Prompt** — `STOP after creating ONE artifact` is the explicit terminal directive.
- **Guardrail** — "Create ONE artifact per invocation" is repeated as a separate guardrail item.
- **Anti-skip** — "Never skip artifacts or create out of order" prevents skipping ahead of the first ready artifact.
- **Anti-fabrication** — "Use the schema's artifact sequence, don't assume specific artifact names" prevents the agent from inventing a different ordering.
- **Verification** — "Verify the artifact file exists after writing before marking progress" — the file write must be confirmed before STOP.

### Variations
- **`new` variant** — even stronger: the skill stops after *zero* artifact creations. It only displays the first artifact's instructions. The user must explicitly continue.
- **`continue` standard variant** — STOP after one artifact creation.
- **`continue` complete variant** — when all artifacts are done, `STOP` with a "ready to apply or archive" suggestion.
- **`ff` and `propose` opposite variant** — explicitly loop until `applyRequires` is satisfied; don't STOP after one.
- **Apply skill variant** — different rate-limiting model: not "one artifact" but "one task at a time within tasks.md", with pause-conditions for stopping early.

## Cross-References

### Relies On Assumptions
- That LLMs reliably honor explicit STOP keywords (calibrated to LLM tendency to over-help).
- That users can re-invoke skills cheaply (calling `/opsx:continue` is low-friction).
- That single-artifact output gives reviewers enough context to evaluate quality.

### Protected By Interceptions
- "STOP after creating ONE artifact" itself is an attention-director / terminal interception.
- "Never skip artifacts or create out of order" prevents lookahead optimization.
- "Verify the artifact file exists after writing before marking progress" prevents claiming completion without writing.

### Composes With Patterns
- `open-spec--cognitive--topological-order-reasoning` — "first ready" selection requires DAG reasoning.
- `open-spec--behavioral--read-context-then-implement` — read before write is the predecessor step.
- `open-spec--cognitive--cli-mediated-ground-truth` — re-invocation re-queries the CLI for fresh state.

### Instances Across Frameworks
- **BMAD**: step-file architecture (`bmad--cognitive--step-file-sequential-reasoning`) is more aggressive — physical file separation prevents loading multiple steps. OpenSpec uses prompt-level STOP without file separation.
- **Claude Code**: ExitPlanMode is the structural equivalent of STOP at end of plan mode.
- **Spec Kit**: per-command boundaries serve a similar role (specify creates spec.md and stops).
- OpenSpec's variant is distinctive in offering both the rate-limited (`continue`) and the looping (`ff`) skills as parallel choices rather than picking one.

### Theory Linkage
Implements **autonomy-theory** at the constant-oversight end (single-step rate limit forces user re-engagement between artifacts). Also implements **error-theory** at architectural end — STOP keyword + anti-skip rule prevent the cascading-error mode where artifact N+1 builds on a wrong artifact N. The framework's choice to also offer `ff` (opposite stance) is a **graduated-autonomy** position at the user-selectable level.

## Economic Attributes
- **Cost Tier**: medium per artifact (each invocation costs CLI roundtrips + read + write); aggregate cost depends on schema size.
- **When to Skip**: when the user prefers the loop variant — invoke `ff` or `propose` instead.
- **Tradeoff**: more user-review touchpoints in exchange for tight quality control per artifact. Doubles the invocation count vs `ff` for spec-driven schema (4 artifacts = 4 invocations).
