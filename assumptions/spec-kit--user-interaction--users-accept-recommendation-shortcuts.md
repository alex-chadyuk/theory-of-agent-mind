# Assumption: Users Prefer Recommendation-Based Shortcuts Over Open-Ended Decision Making

## Metadata
- **Framework**: spec-kit
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 105-126
- **Quote**:
> - For multiple-choice questions:
>    - **Analyze all options** and determine the **most suitable option** based on:
>       - Best practices for the project type
>       - Common patterns in similar implementations
>       - Risk reduction (security, performance, maintainability)
>    - Present your **recommended option prominently** at the top with clear reasoning (1-2 sentences explaining why this is the best choice).
>    - Format as: `**Recommended:** Option [X] - <reasoning>`
>    [...]
>    - After the table, add: `You can reply with the option letter (e.g., "A"), accept the recommendation by saying "yes" or "recommended", or provide your own short answer.`

### Supporting Evidence
- **File**: templates/commands/clarify.md, lines 122-126 — For short-answer style: "Provide your **suggested answer** based on best practices and context. Format as: `**Suggested:** <your proposed answer> - <brief reasoning>` / Then output: `You can accept the suggestion by saying 'yes' or 'suggested', or provide your own answer.`"
- **File**: templates/commands/clarify.md, lines 127-129 — "If the user replies with 'yes', 'recommended', or 'suggested', use your previously stated recommendation/suggestion as the answer."
- **File**: templates/commands/specify.md, lines 182-213 — For NEEDS CLARIFICATION items, the specify command presents options in a table with implications, providing a structured decision framework rather than open-ended questions.

## The Assumption

Spec Kit assumes users prefer a recommendation-first interaction model where the agent proposes the best option and the user can simply say "yes" to accept it. Every clarification question is designed with a prominent recommendation at the top, followed by alternatives in a table. Users can accept recommendations with a single word ("yes", "recommended", "suggested") rather than analyzing all options. This assumes users trust the agent's judgment enough to accept its recommendations in many cases and prefer efficiency over exhaustive evaluation.

## Why This Is an Assumption

This is a user behavior and trust model claim. Some users may be uncomfortable accepting AI recommendations without understanding all options. Some contexts (security, compliance, architecture) may require explicit human deliberation rather than default-acceptance. A framework making a different assumption might present options neutrally without a recommendation, forcing users to actively choose. The recommendation-shortcut pattern may also create a bias toward the agent's preferences, reducing the user's sense of ownership over decisions.

## Implications

This assumption creates a fast-path clarification workflow where engaged users can quickly resolve ambiguities ("yes, yes, B, yes, done") without deep analysis of each option. It also creates a risk of rubber-stamping: users who consistently accept recommendations may end up with specifications that reflect the agent's biases rather than their actual needs. The framework partially mitigates this by requiring reasoning with each recommendation, but time-pressured users may skip reading the reasoning.

## Dependencies and Conflicts

### Depends On
- Agent recommendations are generally high-quality and contextually appropriate
- Users trust the agent enough to accept recommendations without deep analysis
- The recommendation + reasoning format provides sufficient basis for informed consent
- Users understand they can override recommendations when needed

### Conflicts With
- High-stakes domains where every decision requires explicit human deliberation
- Users who distrust AI judgment and want to evaluate all options independently
- Regulatory environments where "the AI recommended it" is insufficient justification

### Related Patterns
- Recommendation-first interaction pattern (suggest then let user override)
- Single-word acceptance shortcuts ("yes" = accept recommendation)
- Structured option tables with implications columns

### Related Interceptions
- Prominent recommendation formatting ensures users see the suggested option first
- Reasoning requirement ensures recommendations are justified
- Alternative options table ensures users can override
