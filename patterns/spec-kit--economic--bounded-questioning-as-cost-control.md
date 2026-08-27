# Pattern: Bounded Questioning as Cost Control

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 106-109
- **Quote**:
> - Only mark with [NEEDS CLARIFICATION: specific question] if:
>   - The choice significantly impacts feature scope or user experience
>   - Multiple reasonable interpretations exist with different implications
>   - No reasonable default exists
> - **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**

### Additional Occurrences
- **templates/commands/clarify.md, lines 91-93**: `Generate (internally) a prioritized queue of candidate clarification questions (maximum 5). Do NOT output them all at once.`
- **templates/commands/clarify.md, lines 96-100**: `Only include questions whose answers materially impact architecture, data modeling, task decomposition, test design, UX behavior, operational readiness, or compliance validation.`
- **templates/commands/specify.md, lines 108-109**: `Prioritize clarifications by impact: scope > security/privacy > user experience > technical details`
- **templates/commands/checklist.md, lines 43-44**: `Derive up to THREE initial contextual clarifying questions (no pre-baked catalog).`
- **templates/commands/checklist.md, lines 73**: `Do not exceed five total questions.`
- **templates/commands/specify.md, lines 180-182**: `**LIMIT CHECK**: If more than 3 markers exist, keep only the 3 most critical (by scope/security/UX impact) and make informed guesses for the rest`

## Pattern Description

Spec Kit imposes hard numeric caps on human-agent interaction at every questioning boundary: 3 NEEDS CLARIFICATION markers in specify, 5 questions in clarify, 3+2 questions in checklist. These are not soft guidelines -- they are enforced limits with explicit pruning mechanisms (the LIMIT CHECK in specify.md actively removes excess markers).

The caps create a fixed-cost envelope for each pipeline stage. Regardless of how ambiguous the input is, the maximum cost of the questioning phase is bounded. This is a deliberate economic constraint: the framework accepts that some ambiguities will be resolved with incorrect assumptions (incurring rework cost later) rather than allowing unbounded questioning (incurring potentially larger upfront cost with diminishing returns).

The priority ordering (scope > security > UX > technical) determines which questions survive the cap. This is an implicit cost-benefit ranking: scope ambiguities have the highest downstream cost if resolved incorrectly, so they are always worth the questioning cost. Technical detail ambiguities have the lowest downstream cost (easier to fix during implementation), so they are resolved with informed guesses.

## Underlying Theory

Two economic principles intersect here:

1. **Pareto principle applied to questioning**: Most of the value from clarification comes from the top 3-5 questions. The cap forces the agent to identify these high-value questions rather than exhaustively listing every ambiguity.

2. **Opportunity cost of human attention**: Each question costs human time and attention. The framework treats human input as a scarce, expensive resource and rations access to it. Informed defaults are "cheap" (token cost only); human answers are "expensive" (human time + token cost for the Q&A round).

## Mechanism

### Structure
```
1. Agent identifies ALL ambiguities (unbounded internal scan)
2. Agent ranks by Impact * Uncertainty heuristic
3. Agent applies priority ordering: scope > security > UX > technical
4. Agent truncates to hard cap (3 for specify, 5 for clarify, 3+2 for checklist)
5. Above-cap items → [NEEDS CLARIFICATION] or interactive question
6. Below-cap items → informed guess, documented as assumption
7. LIMIT CHECK actively removes excess markers (specify.md, line 180)
```

### Enforcement
- **specify.md**: LIMIT CHECK step counts markers and prunes to 3 most critical
- **clarify.md**: Stop conditions tied to count ("You reach 5 asked questions")
- **clarify.md**: Sequential presentation ("Do NOT output them all at once") prevents batch-dumping
- **checklist.md**: Explicit cap of 5 total questions with justification required for Q4/Q5

### Variations
- **specify.md (3 markers)**: Non-interactive, embedded in document, highest threshold for inclusion
- **clarify.md (5 questions)**: Interactive, one-at-a-time, with recommendations to minimize answer cost
- **checklist.md (3+2 questions)**: Semi-interactive, initial 3 with optional 2 follow-ups requiring justification

## Cross-References

### Relies On Assumptions
- That the top 3-5 ambiguities capture the majority of downstream rework risk
- That LLMs can reliably rank ambiguities by impact
- That informed guesses for below-cap items are correct often enough to justify skipping human input

### Protected By Interceptions
- LIMIT CHECK in specify.md actively prunes excess markers
- Sequential questioning in clarify.md prevents overwhelming the user
- The recommendation system in clarify.md (lines 105-113) reduces the cost of each human answer by providing a default the user can accept

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (the cognitive mechanism behind this economic pattern)
- spec-kit--economic--optional-quality-layers (the clarify command is itself an optional quality layer)
- spec-kit--economic--specification-heavy-implementation-light (questioning budget concentrated in spec phase)

### Instances Across Frameworks
- **Superpowers**: Uses uncertainty-escalation (surface ambiguity to user) but without numeric caps. The user-facing question count is not bounded.
- **Get-Shit-Done (GSD)**: Uses dream-extraction-questioning with convergence-based bounding (stop when answers converge) rather than count-based bounding. This is potentially more adaptive but less predictable in cost.

### Theory Linkage
Implements bounded rationality (Herbert Simon): rather than seeking perfect information, the framework satisfices by gathering the most impactful information within a fixed budget. The hard caps are the "aspiration level" that triggers search termination.

## Economic Attributes
- **Cost Tier**: low -- the caps ensure questioning phases consume a predictable, bounded number of tokens and human-time
- **When to Skip**: Never; removing the caps would unbind the interaction loop (the cap is the mechanism, not an optional feature)
- **Tradeoff**: Predictable cost per pipeline stage. Sacrifices completeness -- some genuine ambiguities are resolved with assumptions that may be wrong, creating rework cost during implementation. The framework implicitly values predictable upfront cost over unpredictable but potentially lower total cost.
