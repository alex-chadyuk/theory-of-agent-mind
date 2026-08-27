# Pattern: Uncertainty Bounding via Hard Caps

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 91-100
- **Quote**:
> Generate (internally) a prioritized queue of candidate clarification questions (maximum 5). Do NOT output them all at once. Apply these constraints:
> - Maximum of 5 total questions across the whole session.

### Additional Occurrences
- **templates/commands/specify.md, lines 106-109**: `- **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total** - Prioritize clarifications by impact: scope > security/privacy > user experience > technical details`
- **templates/commands/specify.md, lines 180-182**: `**LIMIT CHECK**: If more than 3 markers exist, keep only the 3 most critical (by scope/security/UX impact) and make informed guesses for the rest`
- **templates/commands/clarify.md, lines 131-134**: `Stop asking further questions when: - All critical ambiguities resolved early (remaining queued items become unnecessary), OR - User signals completion ("done", "good", "no more"), OR - You reach 5 asked questions.`

## Pattern Description

Spec Kit enforces hard numeric caps on the number of uncertainties an agent may surface at each pipeline stage. During specification (`/speckit.specify`), the agent may insert at most 3 `[NEEDS CLARIFICATION]` markers. During clarification (`/speckit.clarify`), the agent may ask at most 5 questions across the entire session. These caps force the agent to prioritize which uncertainties matter most rather than producing an exhaustive list of every possible ambiguity.

The prioritization is not arbitrary -- it follows an explicit heuristic: `Impact * Uncertainty`. Within the specify command, the priority ordering is codified as `scope > security/privacy > user experience > technical details`. The agent must make informed guesses for everything below the cap threshold, documenting those guesses as assumptions rather than surfacing them as blocking questions.

## Underlying Theory

LLMs, when asked to identify ambiguities, tend to over-identify. Without a cap, an agent could generate dozens of clarification questions, overwhelming the human and stalling the pipeline. The hard cap forces the agent to exercise judgment about which unknowns truly matter -- a form of bounded rationality that mirrors how experienced engineers triage uncertainty. The belief is that most uncertainties can be resolved with reasonable defaults, and only a small number genuinely require human input.

Without this pattern, the pipeline would suffer from "analysis paralysis" -- the specification phase would become an unbounded question-answer loop that never converges to a plan.

## Mechanism

### Structure
1. Agent scans specification for ambiguities across all categories
2. Agent generates a candidate list of questions (unbounded internally)
3. Agent applies `Impact * Uncertainty` heuristic to rank candidates
4. Agent truncates to the hard cap (3 for specify, 5 for clarify)
5. For items below the cap: make informed guess and document in Assumptions section
6. For items at or above the cap: present as [NEEDS CLARIFICATION] or interactive question

### Enforcement
- Prompt text in specify.md includes a **LIMIT CHECK** step that actively counts markers and removes excess ones
- Prompt text in clarify.md includes explicit stop conditions tied to the count
- The sequential questioning loop in clarify.md prevents batch-dumping all questions at once

### Variations
- **specify.md**: 3-marker cap, non-interactive, markers embedded in document
- **clarify.md**: 5-question cap, interactive (one question at a time), answers integrated incrementally into spec
- **checklist.md**: Up to 5 total questions for scope clarification (lines 73: "Do not exceed five total questions")

## Cross-References

### Relies On Assumptions
- That humans prefer bounded interaction over exhaustive questioning
- That most ambiguities have reasonable defaults derivable from context and industry standards

### Protected By Interceptions
- The LIMIT CHECK in specify.md actively prunes excess markers
- The stop-condition logic in clarify.md prevents exceeding the cap

### Composes With Patterns
- spec-kit--cognitive--impact-uncertainty-prioritization (the ranking heuristic)
- spec-kit--cognitive--recommendation-first-questioning (biasing toward defaults)
- spec-kit--cognitive--what-not-how-separation (constraining what gets asked about)

### Instances Across Frameworks
- Superpowers has uncertainty-escalation but without numeric caps
- Get-Shit-Done uses dream-extraction-questioning with a different bounding mechanism (convergence-based rather than count-based)

### Theory Linkage
Implements bounded rationality -- forcing satisficing behavior rather than optimizing (asking every possible question). Aligns with Herbert Simon's theory that decision-makers under resource constraints should seek "good enough" rather than optimal information.

## Economic Attributes
- **Cost Tier**: low -- the cap reduces token expenditure by truncating the questioning phase
- **When to Skip**: Never; removing the cap would unbind the interaction loop
- **Tradeoff**: Some genuine ambiguities may be resolved with incorrect assumptions, requiring downstream rework. The framework accepts this risk as cheaper than exhaustive upfront questioning.
