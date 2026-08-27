# Assumption: High-Reasoning Models Are Required for Both Planning and Implementation

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 158-160
- **Quote**:
> ## Usage Notes
>
> **Model selection**: OpenSpec works best with high-reasoning models. We recommend Opus 4.5 and GPT 5.2 for both planning and implementation.

### Supporting Evidence
- **File**: README.md, lines 162 — context-hygiene note immediately follows: "OpenSpec benefits from a clean context window. Clear your context before starting implementation and maintain good context hygiene throughout your session." This pairs the model recommendation with a complementary user-side defense.
- **File**: README.md, line 172 — contributing guideline: "PRs containing AI-generated code should mention the coding agent and model used (e.g., 'Generated with Claude Code using claude-opus-4-5-20251101')." OpenSpec wants to *track* which models are being used in contributions, suggesting model-tier matters for output quality.
- **File**: src/core/templates/workflows/sync-specs.ts, lines 109-115 — "Intelligent merging" demands LLM judgment beyond what a smaller model would handle reliably.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 63-77 — bulk-archive's conflict resolution requires multi-file reasoning across deltas + codebase.
- **File**: src/core/templates/workflows/verify-change.ts, lines 76-101 — verify's three-dimension audit (Completeness/Correctness/Coherence) requires sustained multi-file reasoning.

## The Assumption

OpenSpec assumes that the most capability-demanding skills (sync-specs intelligent merging, bulk-archive conflict resolution, verify's three-dimension audit, explore's "thinking partner" stance) require high-reasoning frontier models — specifically calling out "Opus 4.5 and GPT 5.2" as the recommended tier. Lower-tier models are not blocked, but the framework signals it does not trust them to complete the harder paths reliably. Recommending two specific models (one Anthropic, one OpenAI) suggests the assumption is about *capability tier* rather than model family.

## Why This Is an Assumption

The assumption is empirically grounded but unverified by the framework's own tests — `test/` is structural (CLI parsing, schema resolution, archive moves), not behavioral. The framework has no per-host model detection, no warning when a smaller model is detected, no fallback prompts tuned for cheaper models. The recommendation lives entirely in the README's "Usage Notes" — a user-facing note, not a structural enforcement. A framework that disbelieved this would either: (a) include model-tier-aware prompt branching (e.g., simpler bulk-archive logic for smaller models), (b) hard-code a model preference into the install flow, or (c) refuse to install advanced workflows on hosts known to use smaller defaults. OpenSpec accepts the risk that users will ignore the recommendation.

## Implications

This couples OpenSpec's quality-of-output to the user's model-selection discipline. (1) **The "core" profile gates capability indirectly.** By installing only `propose, explore, apply, sync, archive` by default, OpenSpec keeps small-model users away from the most reasoning-intensive workflows (`verify`, `bulk-archive`) which require explicit profile expansion. (2) **No degraded-mode prompts.** The same prose runs against both Opus 4.5 and any other model — there is no "if the model is small, use this simpler path" branch. (3) **Cost sensitivity is implicit.** OpenSpec does not enumerate "what tasks warrant which model" the way Claude Code does (Claude Code has explicit cost-aware prompts in its system materials). It defers the cost/quality tradeoff entirely to the user. (4) **Failure modes are more likely on smaller models.** The known data-loss bug in parallel merge (`openspec-parallel-merge-plan.md`) is more likely to surface when a less-capable model is doing the agent-driven sync — but no model-tier safety net exists.

## Dependencies and Conflicts

### Depends On
- Users will read the README's "Usage Notes" before adopting OpenSpec at scale (a section near the bottom of the README, after Docs and Community Schemas).
- The host harness lets users select frontier models for their session.
- Frontier models (Opus 4.5, GPT 5.2) actually deliver the cross-file reasoning quality OpenSpec needs.

### Conflicts With
- spec-kit's agent-agnostic stance — spec-kit explicitly avoids naming model recommendations, treating model-tier as the user's domain.
- Frameworks targeting cost-conscious teams that explicitly support smaller models (e.g., aider's tiered prompts).
- BMAD's `bmad--llm-behavior--model-agnostic-with-implicit-tiers.md` — BMAD assumes implicit tiers, but doesn't name specific models in user-facing copy.

### Related Patterns
- README-level model recommendation (no in-prompt branching)
- Profile-gated capability access (core vs custom workflows)
- User-supplied context hygiene (pair with model recommendation)

### Related Interceptions
- "Clear your context before starting implementation" (README.md:162) is a paired interception that hides the model-quality dependency: even strong models degrade with context rot, so the user is told to mitigate that themselves.
- The `core` profile's restriction to 5 of 11 workflows acts as a soft model-tier-protection: harder skills are opt-in.

### Theory Linkage
- Connects to a Compliance Theory positioned `persuasion-based` at the user level (recommendation in the README), even though within the prompt corpus OpenSpec leans `structure-based`.
- Strongly implies an Error Theory tilted `architectural` (failure happens because the model is "not big enough"), in tension with OpenSpec's other interceptions which target `psychological` failure modes (auto-select, mirror).
