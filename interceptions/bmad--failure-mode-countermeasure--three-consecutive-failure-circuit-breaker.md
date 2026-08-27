# Interception: Three Consecutive Failure Circuit Breaker

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLM entering infinite retry loops on fundamentally broken approaches
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 285
- **Quote**:
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>

## The Interception

### Trigger
During implementation (Step 5 of dev-story), when the LLM has failed to implement a task/subtask three times consecutively.

### Redirect
Instead of continuing to retry the same approach (or minor variations), the LLM must HALT execution and escalate to the human for guidance.

### Mechanism
A simple numeric threshold (3 failures) combined with a mandatory HALT. The circuit breaker pattern prevents resource waste and context exhaustion from unbounded retries.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs in agentic mode will retry failed implementations indefinitely, often making the same mistake or minor variations of the same mistake. Each retry consumes context window space, and after enough retries, the accumulated context of failed attempts degrades the quality of subsequent attempts (context rot). Without a circuit breaker, the LLM can exhaust its entire context window on retry attempts.

### How Common Is This Failure
Frequent. LLMs in autonomous execution mode lack the meta-cognitive ability to recognize when they are stuck on a fundamentally flawed approach. They will continue to apply variations of the same strategy rather than seeking alternative approaches.

### Model Specificity
All LLMs in agentic mode. The problem is worse for models that are more persistent and less likely to give up (Claude in extended thinking mode, GPT-4 with chain-of-thought).

## Layering

### Layer Depth
First-order interception functioning as a safety valve within the execution loop.

### Related Interceptions
- Spec loop iteration limit (max 5) in quick-dev step-04 provides a similar circuit breaker for the spec revision cycle
- HALT conditions override normal flow (priority override) is the broader stopping policy this fits within
- Human checkpoint gates provide additional escalation points

### Guards Pattern
Guards the execution efficiency pattern -- preventing unbounded resource consumption on stuck implementations.

### Based On Assumption
Three consecutive failures indicate a fundamental approach problem that requires human insight rather than more LLM retries. The framework assumes humans can provide the creative insight to unstick blocked implementations.

## Effectiveness

### Evidence of Effectiveness
The threshold of 3 is well-calibrated -- low enough to prevent significant waste but high enough to allow legitimate retry (implementation failures often resolve in 1-2 retries due to simple mistakes). The mandatory HALT with escalation ensures human oversight is engaged when the LLM is genuinely stuck.

### Potential Weaknesses
The circuit breaker counts "consecutive" failures but does not define what constitutes a discrete "failure" versus a continuation of the same failure. An LLM might reset the counter by claiming partial progress before the third failure.

### Comparable Approaches
Get-Shit-Done uses a fix-attempt limit with similar escalation. The specific threshold (3 vs Get-Shit-Done's 3) suggests convergent design on this number as an optimal retry limit. Superpowers does not have an explicit failure circuit breaker.
