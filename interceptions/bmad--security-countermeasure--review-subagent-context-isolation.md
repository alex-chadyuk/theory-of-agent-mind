# Interception: Review Subagent Context Isolation (Anti-Anchoring)

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: security-countermeasure
- **Target Failure Mode**: Review bias from shared context between implementer and reviewer
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 9-11
- **Quote**:
> - The Blind Hunter subagent receives NO project context -- diff only.
> - The Edge Case Hunter subagent receives diff and project read access.
> - The Acceptance Auditor subagent receives diff, spec, and context docs.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 25
- **Quote**:
> Launch three subagents without conversation context.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md
- **Lines**: 21
- **Quote**:
> Invoke the `bmad-review-adversarial-general` skill in a subagent with the changed files. The subagent gets NO conversation context -- to avoid anchoring bias.

## The Interception

### Trigger
During code review, when review subagents are spawned. Each reviewer gets a specifically calibrated subset of context.

### Redirect
Instead of giving reviewers access to the implementer's reasoning, conversation history, or justifications, each reviewer is isolated to a specific context subset: Blind Hunter gets only the diff (no spec, no context, no project access), Edge Case Hunter gets diff plus project read access, and Acceptance Auditor gets diff plus spec plus context docs. None receive conversation context.

### Mechanism
Information asymmetry by design. The graduated context levels create three independent review perspectives: (1) pure code quality (Blind Hunter sees only code), (2) integration quality (Edge Case Hunter sees code in project context), (3) spec compliance (Acceptance Auditor sees code against requirements). The conversation context exclusion prevents anchoring bias -- the reviewer cannot be influenced by the implementer's justifications for their approach.

### Security Relevance
This functions as a security countermeasure because it prevents prompt injection through conversation context. If the implementation conversation contains manipulative reasoning (e.g., "this approach is correct because..."), that reasoning cannot influence the review subagents. This is analogous to separation of duties in security architecture.

## Failure Mode Analysis

### What Goes Wrong Without This
When reviewers share the implementer's conversation context, they are anchored to the implementer's reasoning. The implementer's justifications for questionable decisions become persuasive context for the reviewer, reducing review effectiveness. In security terms, a compromised implementation conversation (e.g., through prompt injection) could propagate to compromise the review.

### How Common Is This Failure
Anchoring bias in LLM reviews is very frequent when context is shared. The security concern (prompt injection propagation) is less common but higher impact.

### Model Specificity
All LLMs are susceptible to anchoring bias. The context isolation is model-agnostic.

## Layering

### Layer Depth
First-order countermeasure with architectural enforcement (subagent spawning provides process isolation).

### Related Interceptions
- Anti-sycophancy adversarial review provides persona-level bias countermeasures
- Graduated context levels (diff only -> diff+project -> diff+spec+project) create orthogonal review perspectives
- The recommendation to use a different LLM for code review adds model-level diversity to process isolation

### Guards Pattern
Guards the review independence pattern -- ensuring reviews are genuinely independent of the implementation process.

### Based On Assumption
Shared context between implementer and reviewer inevitably biases the review. The framework assumes that process isolation (separate subagents), information isolation (no conversation context), and optionally model isolation (different LLM recommendation) are all necessary for genuine review independence.

## Effectiveness

### Evidence of Effectiveness
The explicit naming of "anchoring bias" in the one-shot step shows that this is a deliberate anti-bias measure, not an accidental implementation detail. The graduated context levels (three distinct information subsets) show sophisticated design thinking about what each reviewer needs to see vs. what would bias them.

### Potential Weaknesses
Process isolation via subagents may not be available in all environments (the fallback is generating prompt files for manual execution). The Acceptance Auditor necessarily shares some context with the implementation (the spec), creating a potential anchoring vector.

### Comparable Approaches
Superpowers uses subagent distrust as an anti-hallucination measure. Get-Shit-Done does not have explicit reviewer isolation. BMAD's graduated context isolation with explicit anchoring-bias prevention is architecturally distinctive.
