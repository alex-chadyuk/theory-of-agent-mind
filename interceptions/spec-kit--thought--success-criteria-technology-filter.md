# Interception: Success Criteria Technology Filter

## Metadata
- **Framework**: Spec Kit
- **Type**: thought
- **Target Failure Mode**: LLMs embedding technology-specific metrics in specification success criteria
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 288-310
- **Quote**:
> Success criteria must be:
> 1. **Measurable**: Include specific metrics (time, percentage, count, rate)
> 2. **Technology-agnostic**: No mention of frameworks, languages, databases, or tools
> 3. **User-focused**: Describe outcomes from user/business perspective, not system internals
> 4. **Verifiable**: Can be tested/validated without knowing implementation details
>
> **Bad examples** (implementation-focused):
> - "API response time is under 200ms" (too technical, use "Users see results instantly")
> - "Database can handle 1000 TPS" (implementation detail, use user-facing metric)
> - "React components render efficiently" (framework-specific)
> - "Redis cache hit rate above 80%" (technology-specific)

## The Interception

### Trigger
Activates when the LLM generates success criteria for the specification. The trigger is the production of any metric that references a specific technology (API, database, React, Redis) or describes system internals rather than user-observable outcomes.

### Redirect
Each bad example includes a parenthetical correction showing the transformation: "API response time is under 200ms" becomes "Users see results instantly." The redirect reframes metrics from the system's perspective to the user's perspective, and from technology-specific measurements to technology-agnostic outcomes.

### Mechanism
Inline prompt text with a four-part quality filter (Measurable, Technology-agnostic, User-focused, Verifiable) followed by contrastive examples. The bad examples are annotated with correction strategies, making this a teach-by-example approach. The good examples (lines 299-303) demonstrate the target output format.

## Failure Mode Analysis

### What Goes Wrong Without This
Success criteria become implementation decisions in disguise. "API response time under 200ms" commits to having an API before the plan phase determines the architecture. "Redis cache hit rate above 80%" commits to using Redis. These premature technology commitments undermine the separation between specification and planning, potentially forcing suboptimal architecture choices.

### How Common Is This Failure
Common. LLMs trained on technical documentation naturally produce metrics in implementation terms. The framework provides four specific bad examples, each targeting a different technology category (API/database/framework/cache), suggesting this failure manifests across technology domains consistently.

### Model Specificity
Applies to all LLMs. The tendency to use implementation-specific metrics is a function of training data composition, not model architecture. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order interception. Reinforces the what-not-how enforcement at the specific level of success criteria, which are a common "leak point" where implementation details infiltrate specifications.

### Related Interceptions
- What-not-how enforcement (parent principle)
- Anti-scope-confusion countermeasure (broader defense)
- Specification Quality Validation checklist (includes "Success criteria are technology-agnostic" check item)

### Guards Pattern
- `spec-kit--cognitive--what-not-how-separation`

### Based On Assumption
- `spec-kit--llm-behavior--llms-conflate-what-and-how`
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`

## Effectiveness

### Evidence of Effectiveness
The contrastive examples (bad vs. good) with inline corrections demonstrate a teaching approach that leverages LLMs' in-context learning capability. The Specification Quality Validation checklist (specify.md line 148) provides a secondary verification: "Success criteria are technology-agnostic (no implementation details)" — creating a feedback loop that catches any items that slip through.

### Potential Weaknesses
The boundary between "technology-agnostic" and "measurable" can conflict. "Users see results instantly" is technology-agnostic but not measurable; "95% of searches return results in under 1 second" is both. An LLM following the filter might produce unmeasurable criteria to avoid mentioning technology. The framework partially addresses this by listing "Measurable" as the first criterion.

### Comparable Approaches
No other analyzed framework explicitly filters technology from success criteria. BMAD's acceptance criteria are technology-agnostic by convention but lack explicit filtering rules. Get-Shit-Done's must-haves focus on user-facing behaviors but do not explicitly prohibit technology-specific metrics.
