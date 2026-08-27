# Pattern: Uniform High-Tier Model Recommendation

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 158-162
- **Quote**:
> ## Usage Notes
>
> **Model selection**: OpenSpec works best with high-reasoning models. We recommend Opus 4.5 and GPT 5.2 for both planning and implementation.
>
> **Context hygiene**: OpenSpec benefits from a clean context window. Clear your context before starting implementation and maintain good context hygiene throughout your session.

### Additional Occurrences
- **`OpenSpec/src/core/templates/workflows/*.ts`** (12 workflow templates): no template references model selection, model tiering, model capability requirements, or cost-per-token considerations. Every skill expects whichever single model the host agent provides for every step (proposal drafting, schema reasoning, code-vs-spec verification, agentic conflict resolution).
- **`OpenSpec/src/core/config.ts` `AI_TOOLS`**: 28 host tools enumerated; `--ai`-style routing is to the *agent platform*, never to a model tier within a platform.
- **`OpenSpec/openspec/specs/*/spec.md`** (38 capability specs): zero references to model tiering, planner-vs-executor assignment, or cheap/quick model paths.
- **`OpenSpec/CONTRIBUTING.md` style note** (`README.md` line 172): "Generated with Claude Code using claude-opus-4-5-20251101" given as the canonical example string for AI-attribution — Opus 4.5 is the assumed default even in maintainer convention.

## Pattern Description

OpenSpec's only model-economics statement is a single README line: **"We recommend Opus 4.5 and GPT 5.2 for both planning and implementation."** There is no model-tiering infrastructure in the framework — no orchestrator that routes "explore" to a cheap model and "verify" to an expensive one, no notion of "this skill needs a planner-class model" baked into any template, no per-skill compute-budget hint. The framework's recommended posture is *uniform high-tier allocation across every workflow phase*.

This makes OpenSpec structurally identical to Spec Kit on the model-allocation axis (no tiering, single model for whole pipeline) but with one additional commitment: it actively recommends the *most expensive* available model. Spec Kit declines to recommend any model; OpenSpec recommends the top of the market.

## Underlying Theory

OpenSpec's combination of (1) heavy probabilistic reasoning skills (verify is multi-file cross-checking; bulk-archive does codebase-search-driven conflict resolution; sync-specs does "intelligent merging") and (2) zero model tiering infrastructure implies a belief that **prompt structure cannot fully compensate for model capability** for these specific workloads. The framework outsources the cost-quality decision to the user, but openly biases the recommendation toward "spend more, ship better." This is the inverse of Spec Kit's implicit position ("template structure compensates for model variation") and the explicit opposite of Superpowers/GSD/Claude Code, all of which formalize cheaper-tier delegation for narrow tasks.

A complementary belief: **agent-tool-agnosticism is more valuable than model-routing optimization**. With 28 host tools and no shared programmatic model-selection API across them, baking model tiers into the framework would either (a) lock OpenSpec to one platform's API or (b) require per-platform model-routing adapters (a 28-way matrix). Recommending a model tier instead of routing to one preserves "works with the tools you already use" (README, line 138).

## Mechanism

### Structure
1. User selects host platform via `openspec init` (Claude / Cursor / Codex / 25 others)
2. User selects which subset of OpenSpec's workflows to install (`profile`)
3. Every installed workflow runs on whatever single model the host platform provides
4. README's "Usage Notes" prompts the human to upgrade their host-platform model tier to top-of-market

### Enforcement
This pattern is enforced *only* by README guidance — there is no runtime check, no warning when a smaller model is detected, no degraded-mode fallback in templates. The 12 workflow templates are written assuming the model can do all of: kebab-case derivation from natural language, JSON parsing, multi-file delta reasoning, RFC-2119 keyword discipline, codebase grep-and-correlate, and idempotent merge inference. Templates make no concession to weaker models.

### Variations
- README mentions both Opus 4.5 *and* GPT 5.2 — the "high reasoning" recommendation is brand-agnostic.
- The Maintainer convention example (`README.md:172`) uses "claude-opus-4-5-20251101" — implicitly the canonical default.
- Some host platforms (e.g., Codex with `$CODEX_HOME/prompts/`) install OpenSpec's commands globally for the agent's full context — but model selection stays at the platform level.

## Cross-References

### Relies On Assumptions
- That users will read the README "Usage Notes" before encountering capability gaps
- That host-platform model selection (Claude Code subscription tier, Cursor model picker, etc.) is the right place to make model-economics decisions
- That heavy reasoning skills (verify, bulk-archive, sync-specs) are the dominant cost driver — and therefore deserve top-tier capability — even if other skills (apply, archive) could run on cheaper models

### Protected By Interceptions
- None at the framework level. Model selection has no fail-safe. A user running OpenSpec on a small model gets degraded behavior silently — the only signal is incidental (e.g., verify produces vague findings, bulk-archive fabricates conflict resolutions).

### Composes With Patterns
- `open-spec--economic--per-request-context-injection` (uniform high-tier compounds the per-call cost)
- `open-spec--economic--bulk-archive-agentic-resolution-spend` (this skill's reasoning depth is the strongest justification for the high-tier recommendation)
- `open-spec--cognitive--cli-mediated-ground-truth` (heavy CLI orchestration burden is acceptable only if the model has tokens-and-attention to spare)

### Instances Across Frameworks
- **Spec Kit** (`spec-kit--economic--uniform-model-allocation`): also no tiering, but doesn't recommend any specific tier — strictly delegates the cost-quality decision to the user. OpenSpec is more opinionated.
- **Claude Code** (`claude-code--economic--autonomy-mode-spectrum` and related): explicit Haiku-for-Explore tiering; mode selection interacts with model selection (plan mode uses parallel agents on full model).
- **BMAD**: uses Haiku for the brief-generation phase, demonstrating cheap-tier delegation for narrow tasks.
- **Superpowers**: explicit three-tier (Opus/Sonnet/Haiku) routing.
- **Get-Shit-Done**: two-tier (Opus planning / Sonnet implementation).

OpenSpec sits with Spec Kit at the no-tiering end of the spectrum, but uniquely **biases up** rather than declining to recommend.

### Theory Linkage
This is OpenSpec's `cost-sensitivity` posture in compact form: "we will not pretend our skills are cheap, and we will not optimize for cheap models. Pay for capability." It pairs with `quality-theory` (outcome-correct via deep reasoning, not process-correct via narrow checklists) and `compliance-theory` (structure-based discipline at the *artifact* layer, not the *cognitive* layer — so the model still needs to reason).

## Economic Attributes
- **Cost Tier**: high — Opus 4.5 / GPT 5.2 for every step is the most expensive routing pattern in the analyzed framework set when combined with OpenSpec's per-request context injection (~50KB) and CLI-orchestration overhead.
- **When to Skip**: Not really skippable — there is no cheap-model fallback path. Users on smaller models silently get degraded verify/sync/bulk-archive behavior. The only "skip" is to avoid the reasoning-heaviest workflows (don't enable verify or bulk-archive in profile).
- **Tradeoff**: Gains agent-tool-agnosticism (preserves the 28-tool reach), simplicity (no routing infrastructure to build or maintain), and capability ceiling (top-tier models handle every skill at full quality). Sacrifices the cost savings available to frameworks that route narrow/mechanical work to cheaper tiers, and silently penalizes users on smaller models without warning. The README's "context hygiene" note also pushes the user to *manually* manage what frameworks like Claude Code automate via compaction — uniform high-tier doesn't include uniform high-context-management.
