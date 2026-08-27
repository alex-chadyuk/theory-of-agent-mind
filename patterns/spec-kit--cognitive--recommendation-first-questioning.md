# Pattern: Recommendation-First Questioning

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: self-interrogation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 104-126
- **Quote**:
> - For multiple-choice questions:
>    - **Analyze all options** and determine the **most suitable option** based on:
>       - Best practices for the project type
>       - Common patterns in similar implementations
>       - Risk reduction (security, performance, maintainability)
>       - Alignment with any explicit project goals or constraints visible in the spec
>    - Present your **recommended option prominently** at the top with clear reasoning (1-2 sentences explaining why this is the best choice).
>    - Format as: `**Recommended:** Option [X] - <reasoning>`

### Additional Occurrences
- **templates/commands/clarify.md, lines 121-125**: For short-answer questions: `Provide your **suggested answer** based on best practices and context. Format as: **Suggested:** <your proposed answer> - <brief reasoning>`
- **templates/commands/clarify.md, lines 127-129**: `If the user replies with "yes", "recommended", or "suggested", use your previously stated recommendation/suggestion as the answer.`
- **templates/commands/specify.md, lines 267-279**: `Make informed guesses: Use context, industry standards, and common patterns to fill gaps` with a list of "reasonable defaults" that should not trigger clarification questions at all

## Pattern Description

When Spec Kit's clarification process presents questions to the user, it does not ask open-ended questions. Instead, the agent must first analyze all possible answers, determine the most suitable option based on best practices, risk reduction, and project context, and then present its recommendation prominently before listing alternatives. The user can accept the recommendation by simply saying "yes" or "recommended."

This inverts the typical Q&A dynamic. Rather than the human doing the analysis work, the agent does the analysis and presents its conclusion. The human's role reduces to validation (accept/reject) rather than generation (figure out the answer). This is reinforced by the specify command's list of "reasonable defaults" -- things the agent should never ask about because industry-standard answers exist.

## Underlying Theory

Open-ended questions impose high cognitive load on the human and produce inconsistent answers. By pre-analyzing options and presenting a recommendation, the framework leverages the agent's ability to rapidly evaluate alternatives while preserving the human's authority to override. This creates an efficient "default + override" interaction pattern.

The theory also accounts for anchoring bias: by making the recommended option prominent, the framework biases toward expert-aligned defaults. This is intentional -- the framework believes that informed defaults are usually correct, and human overrides should be the exception rather than the rule.

## Mechanism

### Structure
1. Agent identifies an ambiguity requiring human input
2. Agent generates 2-5 mutually exclusive options (or a suggested short answer)
3. Agent evaluates options against: best practices, common patterns, risk reduction, project alignment
4. Agent selects the best option and writes 1-2 sentence reasoning
5. Agent presents: `**Recommended:** Option [X] - <reasoning>` prominently at top
6. Agent presents all options in a Markdown table below
7. Agent adds: "You can reply with the option letter, accept the recommendation by saying 'yes', or provide your own short answer"
8. If user says "yes"/"recommended"/"suggested" -> agent uses its own recommendation

### Enforcement
- The formatting requirements in clarify.md are explicit and structured
- The "yes" shortcut acceptance mechanism is hard-coded into the interaction protocol
- The specify.md reasonable defaults list prevents asking about well-known patterns at all

### Variations
- **Multiple-choice format**: Recommendation + table of all options (clarify.md)
- **Short-answer format**: Suggested answer + free-form override (clarify.md)
- **Silent default**: Reasonable defaults that skip questioning entirely (specify.md)

## Cross-References

### Relies On Assumptions
- That LLMs can reliably identify best practices for common technical decisions
- That anchoring toward expert defaults produces better outcomes than unbiased questioning
- That users prefer validation tasks over generation tasks

### Protected By Interceptions
- The user always has the option to provide a custom answer, preventing the agent's recommendation from being the only path
- Answer validation ensures the response maps to a valid option or fits constraints

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (this pattern makes each question within the cap more efficient)
- spec-kit--economic--human-decision-points (the recommendation reduces the cost of each decision point)

### Instances Across Frameworks
- Get-Shit-Done's dream-extraction-questioning is open-ended, asking the user to describe what they want without pre-analyzed options
- Superpowers' uncertainty-escalation presents problems without recommendations

### Theory Linkage
Implements "choice architecture" (Thaler & Sunstein) -- designing the decision environment to nudge toward good outcomes while preserving freedom of choice. The recommendation is a default that the human can override.

## Economic Attributes
- **Cost Tier**: medium -- the agent must analyze options before presenting them, which costs tokens
- **When to Skip**: When the question is genuinely novel and the agent cannot form a reliable recommendation
- **Tradeoff**: Faster human decisions at the risk of anchoring bias; the user may accept a suboptimal recommendation without critical evaluation
