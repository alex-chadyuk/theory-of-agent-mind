# Pattern: NEEDS CLARIFICATION Escalation to Human

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 103-110
- **Quote**:
> 3. For unclear aspects:
>    - Make informed guesses based on context and industry standards
>    - Only mark with [NEEDS CLARIFICATION: specific question] if:
>      - The choice significantly impacts feature scope or user experience
>      - Multiple reasonable interpretations exist with different implications
>      - No reasonable default exists
>    - **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**
>    - Prioritize clarifications by impact: scope > security/privacy > user experience > technical details

### Additional Occurrences
- **templates/commands/clarify.md, lines 24-25**: "This clarification workflow is expected to run (and be completed) BEFORE invoking `/speckit.plan`." -- The clarify command exists specifically to resolve escalated NEEDS CLARIFICATION markers.
- **templates/commands/plan.md, lines 68**: "Fill Technical Context (mark unknowns as 'NEEDS CLARIFICATION')" -- The pattern repeats at the planning stage.
- **templates/commands/implement.md, line 172**: "If tasks are incomplete or missing, suggest running `/speckit.tasks` first" -- An implementation-stage escalation.
- **templates/commands/checklist.md, line 76**: "Suggest up to 3 focused clarification questions" -- Checklists can also escalate to the user.
- **templates/spec-template.md**: Includes `[NEEDS CLARIFICATION: ...]` as a valid placeholder in the template structure.

## Pattern Description

Spec Kit uses a two-tier escalation model. When the agent encounters ambiguity:

**Tier 1 (Self-resolve)**: Make an informed guess using context and industry standards. Document the assumption in the Assumptions section. This is the DEFAULT behavior -- most ambiguities should be resolved this way.

**Tier 2 (Escalate to human)**: Mark with `[NEEDS CLARIFICATION: specific question]` when all three conditions are met: (1) high scope/UX impact, (2) multiple reasonable interpretations, (3) no reasonable default. This is BOUNDED -- maximum 3 markers in a specification, maximum 5 questions in a clarification session.

The escalation is asynchronous and non-blocking within a command: the agent completes the specification with NEEDS CLARIFICATION markers and hands off to the user. The /speckit.clarify command then resolves these markers through an interactive questioning loop before the pipeline proceeds to planning.

This is a graduated escalation: the agent tries self-resolution first, escalates only when genuinely blocked, and the escalation is bounded to prevent over-questioning.

## Underlying Theory

Unbounded escalation to humans creates bottlenecks and frustrates users. Unbounded self-resolution creates silent errors that compound downstream. The NEEDS CLARIFICATION pattern finds a middle ground: the agent demonstrates capability by self-resolving most ambiguities, but has a structured mechanism to escalate genuinely uncertain decisions to the human who has the domain knowledge to resolve them.

## Mechanism

### Structure
```
For each ambiguity encountered:
  1. Can I make a reasonable default assumption?
     YES -> Document in Assumptions section, proceed
     NO -> Check escalation criteria:
       a. High scope/UX impact? AND
       b. Multiple reasonable interpretations? AND
       c. No reasonable default?
       ALL YES -> Mark [NEEDS CLARIFICATION: question]
       ANY NO -> Make best guess, document assumption
  2. After completing specification:
     If NEEDS CLARIFICATION count > 0 -> Suggest /speckit.clarify
     If NEEDS CLARIFICATION count == 0 -> Suggest /speckit.plan
```

### Enforcement
- Hard cap of 3 NEEDS CLARIFICATION markers in specify command
- Hard cap of 5 questions in clarify command
- Impact prioritization (scope > security > UX > technical) when selecting which ambiguities to escalate
- The clarify command is positioned as "recommended BEFORE planning" in the pipeline

### Variations
- **Specify stage**: Max 3 markers, embedded in spec document, resolved by /speckit.clarify
- **Plan stage**: NEEDS CLARIFICATION for technical unknowns, resolved by Phase 0 research
- **Checklist stage**: Up to 3 focused clarification questions, embedded in checklist output

## Cross-References

### Relies On Assumptions
- spec-kit--llm-behavior--llms-over-ask-for-clarification (motivates the cap)
- spec-kit--user-interaction--users-provide-what-not-how (users provide intent, agent resolves details)

### Protected By Interceptions
- spec-kit--behavioral-guardrail--needs-clarification-limit (hard cap of 3)
- spec-kit--behavioral-guardrail--question-limit (hard cap of 5 in clarify)

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (the caps are uncertainty bounds)
- spec-kit--cognitive--recommendation-first-questioning (recommendations reduce need for escalation)
- spec-kit--economic--bounded-questioning-as-cost-control (economic motivation for caps)

### Instances Across Frameworks
- **Superpowers**: Uses uncertainty-escalation but without numeric caps -- any ambiguity surfaces to the user
- **Get-Shit-Done**: Uses deviation rules (4 rules) to determine escalation, with STOP for architectural changes

### Theory Linkage
- Implements graduated autonomy within a command: the agent operates autonomously for low-impact decisions and escalates for high-impact ones. This mirrors Get-Shit-Done's deviation rules but with a simpler two-tier model.
