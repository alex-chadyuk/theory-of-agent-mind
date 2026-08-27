# Pattern: Impact * Uncertainty Prioritization Heuristic

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: resource-estimation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 100
- **Quote**:
> If more than 5 categories remain unresolved, select the top 5 by (Impact * Uncertainty) heuristic.

### Additional Occurrences
- **templates/commands/specify.md, lines 108-109**: `Prioritize clarifications by impact: scope > security/privacy > user experience > technical details`
- **templates/commands/clarify.md, lines 96-99**: `Only include questions whose answers materially impact architecture, data modeling, task decomposition, test design, UX behavior, operational readiness, or compliance validation. Ensure category coverage balance: attempt to cover the highest impact unresolved categories first`

## Pattern Description

When the agent identifies more ambiguities than the hard cap allows, it must select which ones to surface using a multiplicative heuristic: Impact * Uncertainty. Impact measures how much a wrong assumption would affect downstream artifacts (architecture, data model, task decomposition, test design, UX, operations, compliance). Uncertainty measures how confident the agent is in making a reasonable default guess.

This creates a 2D prioritization space where the agent must ask about items that are both high-impact AND highly uncertain, while making default assumptions for items that are either low-impact or low-uncertainty. The specify command adds a secondary ordering: scope > security/privacy > UX > technical details.

## Underlying Theory

Not all ambiguities are equal. A wrong assumption about authentication method (high impact, multiple valid options) costs far more to fix than a wrong assumption about date format (low impact, industry-standard default). The multiplicative heuristic captures this: items that are both highly impactful and genuinely uncertain deserve human attention, while items where either factor is low can be safely defaulted.

This is explicit resource-estimation cognition -- the agent is reasoning about where to allocate the scarce resource of human attention for maximum information gain.

## Mechanism

### Structure
1. Agent generates candidate list of ambiguities (unbounded)
2. For each candidate, estimate Impact (how much downstream work would change if assumption is wrong)
3. For each candidate, estimate Uncertainty (how many reasonable interpretations exist)
4. Multiply Impact * Uncertainty for each candidate
5. Rank by product, select top N (where N = cap)
6. Apply secondary priority ordering (scope > security > UX > technical) as tiebreaker
7. For items below the cap: make informed guess, document in Assumptions

### Enforcement
- Encoded in prompt text as a selection rule when candidates exceed the cap
- The priority ordering in specify.md provides a deterministic tiebreaker
- Not formally verified -- relies on LLM judgment to estimate Impact and Uncertainty

### Variations
- **clarify.md**: Explicit "Impact * Uncertainty" formula with materiality filter (must impact architecture, data modeling, etc.)
- **specify.md**: Simplified priority ordering without explicit multiplication (scope > security > UX > technical)
- **checklist.md**: Uses "risk/impact" for soft-cap prioritization of checklist items (line 189)

## Cross-References

### Relies On Assumptions
- That LLMs can reasonably estimate relative impact and uncertainty
- That the multiplicative combination is a useful approximation (vs. additive or max-based)

### Protected By Interceptions
- None specific -- this is an internal cognitive heuristic without enforcement mechanisms

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (this heuristic decides what fits within the cap)
- spec-kit--cognitive--taxonomy-coverage-scanning (the taxonomy generates the candidate list this heuristic prioritizes)

### Instances Across Frameworks
- Get-Shit-Done uses a "discovery level" concept but without explicit prioritization math
- Superpowers uses uncertainty-escalation but escalates to human rather than prioritizing internally

### Theory Linkage
Implements expected value of information (EVOI) reasoning. In decision theory, the value of obtaining information before deciding is proportional to both the stakes (impact) and the current uncertainty. This heuristic is a simplified version of that principle.

## Economic Attributes
- **Cost Tier**: low -- the heuristic itself is cheap; it optimizes the allocation of expensive human attention
- **When to Skip**: When the total number of ambiguities is already below the cap (no prioritization needed)
- **Tradeoff**: The agent's estimates of impact and uncertainty may be miscalibrated, causing it to ask about the wrong things. But this is still better than random selection or recency-biased selection.
