# Interception: Anti-Over-Questioning Defense

## Metadata
- **Framework**: Spec Kit
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLMs asking excessive clarification questions instead of making informed decisions
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 109, 267-271, 280-286
- **Quote**:
> **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**
>
> 1. **Make informed guesses**: Use context, industry standards, and common patterns to fill gaps
> 2. **Document assumptions**: Record reasonable defaults in the Assumptions section
> 3. **Limit clarifications**: Maximum 3 [NEEDS CLARIFICATION] markers
> 4. **Prioritize clarifications**: scope > security/privacy > user experience > technical details
>
> **Examples of reasonable defaults** (don't ask about these): [5 categories listed]

- **File**: templates/commands/clarify.md
- **Lines**: 92, 104-126
- **Quote**:
> Maximum of 5 total questions across the whole session.
>
> [Recommendation system with "Recommended:" option and "yes"/"recommended" acceptance shortcuts]

## The Interception

### Trigger
This is a composite countermeasure that activates across two commands (specify and clarify) through multiple mechanisms. The triggers are: (1) the agent's impulse to add a [NEEDS CLARIFICATION] marker during specification, (2) the agent's generation of clarification questions during the clarify phase, and (3) the agent's consideration of what topics to ask about.

### Redirect
The countermeasure operates through five coordinated redirects:
1. **Hard caps**: Maximum 3 markers in specify, maximum 5 questions in clarify
2. **Prioritization hierarchy**: scope > security/privacy > UX > technical details
3. **Default provision**: Five categories of reasonable defaults that should not be questioned
4. **Informed guessing**: Explicit instruction to use context and industry standards instead of asking
5. **Recommendation shortcuts**: Each question comes with a recommended answer the user can accept with "yes"

### Mechanism
Multi-layered prompt text defense deployed across two command templates. The layers work synergistically: the reasonable defaults reduce the pool of potential questions, the hard caps limit the remaining questions, the prioritization hierarchy ensures the most important questions are asked first, and the recommendation system minimizes user effort per question. The assumption documentation directive ("Record reasonable defaults in the Assumptions section") provides an escape valve for decisions the agent makes autonomously.

## Failure Mode Analysis

### What Goes Wrong Without This
The specification process becomes an extended interview. The agent generates 10-20 clarification markers in the spec and asks 15-20 questions during clarification, turning a 10-minute specification task into a multi-hour questionnaire. Users abandon the process, provide increasingly low-quality answers, or bypass the framework entirely. The "vibe coding" that Spec Kit opposes becomes more attractive than the bureaucratic specification process.

### How Common Is This Failure
Extremely common. This is arguably Spec Kit's primary failure mode concern — the framework devotes more prompt text to preventing over-questioning than to any other single failure mode. The multi-layered defense (five coordinated mechanisms across two commands) reflects iterative development where simpler interventions proved insufficient.

### Model Specificity
Applies to all LLMs, but severity varies. Models fine-tuned for helpfulness (e.g., those trained with RLHF to ask clarifying questions before acting) exhibit this more strongly. The recommendation system specifically targets this pattern by providing a "fast path" that transforms a question into a confirmation.

## Layering

### Layer Depth
Composite countermeasure with five first-order layers working in parallel. The reasonable defaults list reduces demand on the hard cap budget, creating a dependency chain: fewer reasonable questions -> more budget for critical questions -> better use of the cap.

### Related Interceptions
- NEEDS CLARIFICATION limit (behavioral guardrail component)
- Question limit (behavioral guardrail component)
- Reasonable defaults override (thought interception component)
- Taxonomy-based coverage scan (attention director that channels remaining questions)
- Recommendation-first questioning (pattern that minimizes friction per question)

### Guards Pattern
- `spec-kit--cognitive--uncertainty-bounding`
- `spec-kit--cognitive--recommendation-first-questioning`

### Based On Assumption
- `spec-kit--llm-behavior--llms-over-ask-for-clarification`
- `spec-kit--user-interaction--users-accept-recommendation-shortcuts`

## Effectiveness

### Evidence of Effectiveness
The multi-layered design, with five distinct mechanisms targeting the same failure mode, represents the most elaborate single-failure-mode defense in Spec Kit. The recommendation system (clarify.md lines 104-126) is particularly sophisticated, including: option analysis with best-practice reasoning, prominent recommendation display, acceptance shortcuts ("yes" or "recommended"), and validation of responses. This level of design investment suggests extensive iteration and testing.

### Potential Weaknesses
The hard caps (3 markers, 5 questions) are static regardless of feature complexity. A genuinely complex feature (multi-tenant billing system with regulatory requirements) may need more than 3+5=8 clarification points. The framework's mitigation (re-running `/speckit.clarify`) resets context between sessions. Also, the "informed guessing" redirect may produce incorrect assumptions for unusual domains, and the Assumptions section may not receive sufficient user scrutiny.

### Comparable Approaches
Get-Shit-Done uses discovery levels (shallow/moderate/deep) calibrated to project complexity. BMAD uses persona-appropriate questioning with no explicit caps. Superpowers defers questioning to brainstorming phases. Spec Kit's approach is the most mechanistic — fixed numeric caps with recommendation shortcuts — trading flexibility for predictability.
