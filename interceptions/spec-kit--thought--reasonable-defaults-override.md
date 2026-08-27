# Interception: Reasonable Defaults Override

## Metadata
- **Framework**: Spec Kit
- **Type**: thought
- **Target Failure Mode**: LLMs over-questioning by asking about details that have obvious industry-standard defaults
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 280-286
- **Quote**:
> **Examples of reasonable defaults** (don't ask about these):
>
> - Data retention: Industry-standard practices for the domain
> - Performance targets: Standard web/mobile app expectations unless specified
> - Error handling: User-friendly messages with appropriate fallbacks
> - Authentication method: Standard session-based or OAuth2 for web apps
> - Integration patterns: Use project-appropriate patterns (REST/GraphQL for web services, function calls for libraries, CLI args for tools, etc.)

## The Interception

### Trigger
Activates when the LLM encounters underspecified aspects of a feature description during specification generation. The trigger is the agent's internal impulse to mark something as [NEEDS CLARIFICATION] or to ask the user a question. For the five listed categories, this impulse is intercepted and redirected to using a default instead.

### Redirect
Instead of generating a clarification marker or question, the agent should make an informed guess based on industry standards and document the choice in the Assumptions section. The explicit list of "don't ask about these" topics tells the agent which categories of uncertainty to resolve autonomously rather than delegating to the user.

### Mechanism
Inline prompt text providing a negative instruction ("don't ask about these") paired with resolution strategy ("industry-standard practices for the domain"). Works in conjunction with the NEEDS CLARIFICATION limit (maximum 3) to create budget pressure that forces the agent to apply these defaults rather than spending its limited clarification slots on predictable questions.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs ask an excessive number of clarification questions, many of which have obvious answers. A request for "user authentication" triggers questions about data retention policies, error message formatting, session timeout durations, and OAuth scopes — all of which have well-established industry defaults. This wastes the user's time, creates friction in the specification workflow, and makes the agent appear incompetent by asking questions a knowledgeable developer would know the answer to.

### How Common Is This Failure
Very common. The framework addresses this at two levels: the explicit defaults list (this interception) and the hard cap of 3 NEEDS CLARIFICATION markers. The framework also includes a prioritization hierarchy (line 269-271: "scope > security/privacy > user experience > technical details") suggesting that without guidance, LLMs distribute questions across importance levels indiscriminately.

### Model Specificity
Applies to all LLMs, though the severity varies. Models fine-tuned for helpfulness tend to over-ask more aggressively, interpreting thoroughness as asking about every possible detail. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order interception preventing unnecessary questioning. Works synergistically with the NEEDS CLARIFICATION limit (which provides a hard cap) — this interception reduces demand on the limited clarification budget.

### Related Interceptions
- NEEDS CLARIFICATION limit (hard cap that this interception reduces pressure on)
- Question limit in clarify command (parallel constraint in the clarification phase)
- Anti-over-questioning countermeasure (broader defense)

### Guards Pattern
- `spec-kit--cognitive--uncertainty-bounding`

### Based On Assumption
- `spec-kit--llm-behavior--llms-over-ask-for-clarification`
- `spec-kit--user-interaction--users-provide-what-not-how`

## Effectiveness

### Evidence of Effectiveness
The list covers the five most commonly over-asked categories (data retention, performance, error handling, authentication, integration), suggesting empirical observation of which questions LLMs most frequently ask unnecessarily. The parenthetical "don't ask about these" is unusually direct for Spec Kit, indicating this is a persistent problem requiring explicit prohibition.

### Potential Weaknesses
The list is necessarily incomplete — it covers five categories but LLMs may over-ask about other domains (logging levels, deployment environments, monitoring, backup strategies). The defaults are also context-dependent; "industry-standard practices" is itself somewhat vague and could lead to incorrect assumptions for non-standard domains (embedded systems, real-time trading, medical devices).

### Comparable Approaches
Get-Shit-Done uses "discovery levels" where the agent calibrates questioning depth based on the project's complexity. Superpowers does not explicitly limit questioning but uses a brainstorming-first approach that defers detailed questions. Neither provides an explicit list of defaults to apply.
