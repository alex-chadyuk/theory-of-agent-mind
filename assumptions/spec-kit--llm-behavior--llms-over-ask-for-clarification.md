# Assumption: LLMs Over-Ask for Clarification and Must Be Constrained to Bounded Questioning

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 105-109
- **Quote**:
> 3. For unclear aspects:
>    - Make informed guesses based on context and industry standards
>    - Only mark with [NEEDS CLARIFICATION: specific question] if:
>      - The choice significantly impacts feature scope or user experience
>      - Multiple reasonable interpretations exist with different implications
>      - No reasonable default exists
>    - **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**

### Supporting Evidence
- **File**: templates/commands/specify.md, lines 265-270 — "When creating this spec from a user prompt: 1. **Make informed guesses**: Use context, industry standards, and common patterns to fill gaps / 2. **Document assumptions**: Record reasonable defaults in the Assumptions section / 3. **Limit clarifications**: Maximum 3 [NEEDS CLARIFICATION] markers"
- **File**: templates/commands/specify.md, lines 278-288 — Explicit list of "reasonable defaults (don't ask about these)": data retention, performance targets, error handling, authentication method, integration patterns.
- **File**: templates/commands/clarify.md, lines 91-100 — "Generate (internally) a prioritized queue of candidate clarification questions (maximum 5). Do NOT output them all at once."
- **File**: templates/commands/clarify.md, lines 130-134 — "Stop asking further questions when: All critical ambiguities resolved early / User signals completion / You reach 5 asked questions."
- **File**: templates/commands/clarify.md, lines 87-89 — "For each category with Partial or Missing status, add a candidate question opportunity unless: Clarification would not materially change implementation or validation strategy"

## The Assumption

Spec Kit assumes that LLMs, left unconstrained, will generate excessive clarification questions rather than making reasonable decisions. The framework enforces hard limits: maximum 3 NEEDS CLARIFICATION markers in specify, maximum 5 clarification questions in clarify. It explicitly instructs agents to "make informed guesses" and "use reasonable defaults" instead of asking, providing a list of domains where asking is prohibited (data retention, performance targets, error handling, auth method). This reveals a behavioral model where LLMs are expected to err toward over-asking rather than over-assuming.

## Why This Is an Assumption

This is a behavioral claim about LLMs that may vary by model and context. Some models may under-ask (making silently wrong assumptions), while others may appropriately calibrate their questioning. The specific limits (3 markers, 5 questions) are arbitrary thresholds that may be too restrictive for genuinely complex specifications or too permissive for simple ones. A framework making the opposite assumption (that LLMs under-ask) would mandate minimum clarification requirements rather than maximum limits. The "reasonable defaults" list also embeds opinionated choices about what should not be questioned.

## Implications

This assumption shapes the specify and clarify commands into tightly bounded questioning workflows. It prevents specification analysis paralysis but risks under-specification for complex features where more than 3 genuinely ambiguous decisions exist. The prioritization hierarchy (scope > security/privacy > UX > technical details) means lower-priority ambiguities will be silently resolved by the LLM's defaults, which may not align with user intent. The framework trades potential specification completeness for a faster, less interruptive workflow.

## Dependencies and Conflicts

### Depends On
- LLMs can make reasonable domain-appropriate defaults for unspecified details
- The default choices LLMs make align with user expectations
- 3 clarifications and 5 questions are sufficient for most features
- The prioritization hierarchy correctly ranks clarification importance

### Conflicts With
- Complex multi-domain features that genuinely need more than 3 clarification points
- Environments where incorrect defaults are costly (healthcare, finance, security)
- superpowers' approach of using self-deprecating language to override sycophancy ("you are TERRIBLE at remembering...")

### Related Patterns
- Bounded questioning pattern (hard limits on interaction rounds)
- Default-over-ask pattern (prefer reasonable assumptions to user interruption)
- Prioritized clarification hierarchy (scope > security > UX > technical)

### Related Interceptions
- LIMIT CHECK in specify.md: "If more than 3 markers exist, keep only the 3 most critical"
- Question cap enforcement in clarify.md: "Never exceed 5 total asked questions"
- Reasonable defaults list acts as a whitelist of "never ask about these" topics

### Theory Linkage
- This relates to the sycophancy/compliance psychology dimension of LLM behavior. The framework treats over-asking as a compliance pattern (the LLM wants to appear thorough) rather than a reasoning deficiency.
