# Pattern: Optional Quality Layers (User-Controlled Investment Dial)

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 23-25
- **Quote**:
> Note: This clarification workflow is expected to run (and be completed) BEFORE invoking `/speckit.plan`. If the user explicitly states they are skipping clarification (e.g., exploratory spike), you may proceed, but must warn that downstream rework risk increases.

### Additional Occurrences
- **templates/commands/analyze.md, lines 3-4**: `description: Perform a non-destructive cross-artifact consistency and quality analysis across spec.md, plan.md, and tasks.md after task generation.` -- entirely optional; has no handoff enforcement from tasks.md.
- **templates/commands/checklist.md, lines 1-3**: `description: Generate a custom checklist for the current feature based on user requirements.` -- entirely user-initiated; can be invoked zero or multiple times.
- **templates/commands/tasks.md, lines 10-11**: Handoffs suggest both `speckit.analyze` and `speckit.implement` as next steps, making analyze an optional detour rather than a required gate.
- **templates/commands/implement.md, lines 54-79**: The checklist gate checks existing checklists but proceeds if user says "yes" to incomplete checklists. If no checklists exist, the gate is silently skipped.
- **knowledge-base/frameworks/spec-kit.md, lines 33-38**: "The framework is advisory about: Testing approach (TDD is optional, not mandatory), Discovery depth (clarify is 'recommended before planning' but skippable), Quality checklists (separate command, user-initiated)."

## Pattern Description

Spec Kit creates a quality investment dial with three distinct positions:

1. **Minimum quality (zero optional commands)**: specify -> plan -> tasks -> implement. Skip clarify, analyze, and checklist entirely. The framework warns about "downstream rework risk" but permits this path.

2. **Standard quality (one or two optional commands)**: Add clarify before plan (the recommended path). Optionally add analyze after tasks. This is the framework's intended happy path.

3. **Maximum quality (all optional commands plus custom checklists)**: Run clarify, create multiple domain-specific checklists (security.md, ux.md, api.md, performance.md), run analyze, then implement with all checklist gates active. Each checklist adds another validation layer.

This creates a linear cost curve where each additional quality command adds both token expenditure and pipeline latency, but also reduces downstream rework risk. The user explicitly controls where they land on this curve.

## Underlying Theory

Spec Kit believes that quality requirements vary dramatically across contexts. An exploratory spike investigating feasibility needs minimal specification quality. A production feature with security implications needs maximum quality gates. Rather than imposing a single quality level (which would be too expensive for spikes or too lax for production), the framework makes quality investment explicitly tunable.

This reflects an economic insight: the marginal return on quality investment is not constant. The first quality layer (clarify) has the highest return because it resolves the most impactful ambiguities. Each additional layer has diminishing but non-zero returns.

## Mechanism

### Structure
The quality dial has these layers (in pipeline order):

| Layer | Command | Cost (tokens) | Value Added |
|-------|---------|---------------|-------------|
| 0 | (none) | 0 | Baseline |
| 1 | /speckit.clarify | Medium (5 Q&A rounds) | Resolves top ambiguities |
| 2 | /speckit.checklist (N times) | Low-Medium per checklist | Domain-specific requirement validation |
| 3 | /speckit.analyze | Medium-High (cross-artifact scan) | Consistency and coverage gaps |
| Combined | All layers | High | Maximum pre-implementation confidence |

### Enforcement
- **Clarify**: Handoff in specify.md suggests clarify; clarify.md warns about skipping. But no hard gate prevents going directly to plan.
- **Checklist**: Entirely user-initiated. Once created, checklists become a soft gate in implement.md (lines 54-79) -- but the user can override with "yes."
- **Analyze**: Suggested in tasks.md handoffs but never required. Read-only, so it cannot block the pipeline.

### Variations
- **Exploratory spikes**: clarify.md explicitly names this as a valid skip scenario (line 25)
- **Production features**: Multiple checklists can be stacked (security.md + ux.md + api.md)
- **Regulated domains**: Custom checklists can encode compliance requirements that become soft gates

## Cross-References

### Relies On Assumptions
- That users can accurately judge the appropriate quality level for their context
- That the cost of skipping quality layers is primarily borne by downstream rework, not by catastrophic failure
- That the framework's baseline (specify -> plan -> tasks -> implement) produces minimally acceptable output even without optional layers

### Protected By Interceptions
- Clarify.md's "downstream rework risk" warning
- Implement.md's checklist gate with "Do you want to proceed anyway?" prompt
- Analyze.md's severity classification (CRITICAL findings should block implementation)

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (the clarify layer uses bounded questioning)
- spec-kit--economic--bounded-questioning-as-cost-control (hard limits on each quality layer)
- spec-kit--economic--handoff-based-human-checkpoints (the user decides when to add quality layers)

### Instances Across Frameworks
- **Superpowers**: No quality dial. TDD is "NON-NEGOTIABLE." Delete-and-restart is mandatory for failed attempts. Two-stage review is always active. Quality investment is fixed at maximum.
- **Get-Shit-Done (GSD)**: Quality layers are somewhat tunable through discovery levels (quick/standard/deep/exhaustive), but verification depth at each gate is always enforced. The quality floor is higher than Spec Kit's minimum.

### Theory Linkage
This pattern implements the economic principle of marginal cost-benefit analysis applied to quality investment. Each optional layer has a cost (tokens, time, human attention) and a benefit (reduced rework risk). The framework trusts users to perform this analysis rather than mandating a fixed investment level.

## Economic Attributes
- **Cost Tier**: variable -- from low (skip all optional layers) to high (all layers + multiple checklists)
- **When to Skip**: Exploratory spikes, rapid prototypes, well-understood problem domains with minimal ambiguity
- **Tradeoff**: Flexibility to match quality investment to context. Sacrifices guaranteed minimum quality level -- a user who skips all optional layers may produce specifications with unresolved ambiguities that cause expensive rework during implementation.
