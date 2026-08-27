# Interception: Anti-Scope-Creep via YAGNI Enforcement and Spec Compliance

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Scope creep and over-engineering -- LLM adds unrequested features, over-engineers solutions, or makes "while I'm here" improvements
- **Delivery Mechanism**: prompt-text (distributed across TDD, debugging, code review, brainstorming, and SDD skills)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 150-165
- **Quote**:
> <Bad>
> ```typescript
> async function retryOperation<T>(
>   fn: () => Promise<T>,
>   options?: {
>     maxRetries?: number;
>     backoff?: 'linear' | 'exponential';
>     onRetry?: (attempt: number) => void;
>   }
> ): Promise<T> {
>   // YAGNI
> }
> ```
> Over-engineered
> </Bad>
>
> Don't add features, refactor other code, or "improve" beyond the test.

- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 183-186
- **Quote**:
> 2. **Implement Single Fix**
>    - Address the root cause identified
>    - ONE change at a time
>    - No "while I'm here" improvements
>    - No bundled refactoring

- **File**: skills/receiving-code-review/SKILL.md
- **Lines**: 89-98
- **Quote**:
> ## YAGNI Check for "Professional" Features
>
> ```
> IF reviewer suggests "implementing properly":
>   grep codebase for actual usage
>
>   IF unused: "This endpoint isn't called. Remove it (YAGNI)?"
>   IF used: Then implement properly
> ```
>
> **your human partner's rule:** "You and reviewer both report to me. If we don't need this feature, don't add it."

- **File**: skills/subagent-driven-development/spec-reviewer-prompt.md
- **Lines**: 47-49
- **Quote**:
> **Extra/unneeded work:**
> - Did they build things that weren't requested?
> - Did they over-engineer or add unnecessary features?
> - Did they add "nice to haves" that weren't in spec?

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 143
- **Quote**:
> - **YAGNI ruthlessly** - Remove unnecessary features from all designs

## The Interception

### Trigger
Five distributed trigger points across the framework:
1. **TDD GREEN phase**: After writing minimal code to pass a test, any impulse to add features beyond the test.
2. **Debugging Phase 4**: After identifying root cause, any impulse to make "while I'm here" improvements.
3. **Code review reception**: When reviewer suggests adding features, before implementing.
4. **Spec compliance review**: After subagent reports completion, during independent code inspection.
5. **Brainstorming/design**: During design phase, when features are being scoped.

### Redirect
Each trigger redirects differently:
1. TDD: "Write simplest code to pass the test. Don't add features."
2. Debugging: "ONE change at a time. No bundled refactoring."
3. Code review: "grep codebase for actual usage" -- empirical evidence of whether the feature is needed.
4. Spec compliance: Reviewer checks for "Extra/unneeded work" and flags it.
5. Brainstorming: "YAGNI ruthlessly -- Remove unnecessary features from all designs."

### Mechanism
The anti-scope-creep defense is distributed rather than centralized. It appears at every point in the workflow where scope could expand:
- At design time (brainstorming YAGNI principle)
- At implementation time (TDD minimal code, debugging single fix)
- At review time (code review YAGNI check, spec compliance extra-work detection)

The spec compliance review provides the strongest structural enforcement: a dedicated reviewer specifically checks for "Did they build things that weren't requested?" This creates an external accountability mechanism rather than relying on the implementer's self-discipline.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs are trained on code that includes defensive programming, comprehensive error handling, and extensible architectures. When writing code, they default to these patterns even when they exceed requirements. Over-engineering manifests as: options objects nobody will use, extensibility patterns for features not yet needed, "while I'm here" refactoring that expands the change footprint, and "professional" features suggested by reviewers that serve no actual purpose. Each addition increases complexity, testing burden, and maintenance cost without delivering value.

### How Common Is This Failure
Very common. The TDD skill includes a concrete over-engineering example (retryOperation with backoff options, lines 150-164) labeled "YAGNI," suggesting this pattern was frequently observed. The spec compliance reviewer's explicit "Extra/unneeded work" category indicates this was common enough to warrant a specific review criterion.

### Model Specificity
Applies to all code-generating LLMs trained on production codebases. Models trained on enterprise code are especially prone to over-engineering because their training data contains more extensibility patterns. The "while I'm here" improvement pattern is particularly strong in models that value "code quality."

## Layering

### Layer Depth
First-order interception at five different points in the workflow, creating a defense-in-depth approach to scope creep. The spec compliance review provides a second-order check that catches scope creep missed by the implementer's self-monitoring.

### Related Interceptions
- TDD Iron Law (constrains implementation to what tests require)
- Brainstorming HARD-GATE (constrains scope at design time)
- Debugging single-fix rule (constrains scope during bug fixes)
- Spec compliance review (external check for scope expansion)
- SDD implementer self-review "Did I avoid overbuilding (YAGNI)?" prompt

### Guards Pattern
Guards the principle that implementation should match specification exactly -- nothing more, nothing less. Without anti-scope-creep, implementations gradually expand beyond their specs, making them harder to review, test, and maintain.

### Based On Assumption
LLMs default to maximalist code generation. The framework assumes that without active constraint, every implementation will include unrequested features, and that this is a net negative rather than a positive contribution.

## Effectiveness

### Evidence of Effectiveness
The five-point distribution ensures that scope creep is checked at every workflow phase. The spec compliance reviewer provides independent verification that cannot be self-rationalized away. The code review YAGNI check ("grep codebase for actual usage") provides an empirical rather than subjective basis for the decision.

### Potential Weaknesses
1. The line between "minimal implementation" and "incomplete implementation" is subjective. The LLM might under-build to comply with YAGNI.
2. Some over-engineering improves code quality (error handling, input validation) even if not explicitly requested. The framework's strict YAGNI stance may reject genuinely valuable additions.
3. The "while I'm here" prohibition in debugging may prevent legitimate opportunistic improvements to code being modified.

### Comparable Approaches
YAGNI is a standard software engineering principle, but superpowers' five-point distribution with an independent reviewer checking for scope expansion is more comprehensive than most frameworks' single-instruction approach.
