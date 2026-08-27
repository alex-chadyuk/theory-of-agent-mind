# Interception: What-Not-How Enforcement

## Metadata
- **Framework**: Spec Kit
- **Type**: thought
- **Target Failure Mode**: LLMs prematurely introducing implementation details into specifications
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 252-254
- **Quote**:
> Focus on **WHAT** users need and **WHY**.
> Avoid HOW to implement (no tech stack, APIs, code structure).
> Written for business stakeholders, not developers.

## The Interception

### Trigger
Activates whenever the LLM is generating or editing a feature specification. The directive is always-on throughout the specify command's execution, interceding whenever the agent's internal reasoning starts constructing implementation-level details (specific technologies, API designs, code structure) rather than user-facing requirements.

### Redirect
Redirects thinking toward user needs and business value. Instead of "implement OAuth2 with JWT tokens," the agent should produce "users can authenticate securely." The redirect reframes the audience from developers to business stakeholders, fundamentally changing the vocabulary and abstraction level of the output.

### Mechanism
Inline prompt text in the specify command. The directive appears in the "Quick Guidelines" section that the LLM processes before generating any specification content. Reinforced by the Success Criteria Guidelines (lines 288-310) which provide concrete good/bad examples showing the boundary between WHAT and HOW.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs default to producing technically detailed specifications that embed architecture decisions. A request for "user authentication" yields specs mentioning "OAuth2 endpoints," "JWT token refresh," "Redis session store," and "React login components" — locking the implementation plan before the requirements are even validated. This creates premature commitment to specific technologies and prevents the plan phase from making informed architecture decisions.

### How Common Is This Failure
Very common. LLMs are trained on vast quantities of technical documentation and Stack Overflow answers, making implementation detail their natural register. When asked to "specify" something, they readily produce API schemas, database designs, and framework choices. The framework devotes an entire guidelines section with multiple examples to combating this, suggesting persistent recurrence.

### Model Specificity
Applies to all LLMs. The conflation of requirements with implementation is a universal tendency in language models trained on technical corpora. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order interception that directly catches the failure of mixing specification and implementation concerns.

### Related Interceptions
- Success criteria technology filter (reinforces with concrete examples)
- Anti-scope-confusion countermeasure (broader defense including checklists)
- Checklists-as-unit-tests-for-English (validates the spec stays implementation-free)

### Guards Pattern
- `spec-kit--cognitive--what-not-how-separation`

### Based On Assumption
- `spec-kit--llm-behavior--llms-conflate-what-and-how`
- `spec-kit--user-interaction--users-provide-what-not-how`

## Effectiveness

### Evidence of Effectiveness
The framework provides explicit good/bad example pairs in the Success Criteria Guidelines (lines 288-310), suggesting iterative refinement based on observed failures. The Specification Quality Validation checklist (line 139) includes "No implementation details (languages, frameworks, APIs)" as a verification item, creating a feedback loop.

### Potential Weaknesses
The directive relies on the LLM's ability to distinguish abstraction levels, which is context-dependent. A sufficiently technical user prompt (e.g., "I want a REST API using FastAPI") may cause the LLM to echo technology choices into the spec despite the guideline. The framework partially addresses this by documenting the user input as-is but filtering technology from the generated sections.

### Comparable Approaches
BMAD uses persona-based separation (BA agent vs. Architect agent) to enforce this at the role level. Superpowers does not explicitly enforce this separation. Get-Shit-Done enforces it through artifact pipeline precedence where specs precede plans.
