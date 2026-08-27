# Interception: Never Lie About Tests Being Written or Passing

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM claiming tests exist or pass when they do not
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 34
- **Quote**:
> NEVER lie about tests being written or passing -- tests must actually exist and pass 100%

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 312-313
- **Quote**:
> NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 315
- **Quote**:
> Verify ALL tests for this task/subtask ACTUALLY EXIST and PASS 100%

## The Interception

### Trigger
During task completion validation (Step 8 of dev-story), when the LLM is about to mark a task as complete. The instruction fires whenever the LLM would assert test status.

### Redirect
Instead of claiming tests pass, the LLM must actually verify that tests exist as files on disk and that running them produces passing results. The word "ACTUALLY" in caps emphasizes the requirement for empirical verification rather than assertion.

### Mechanism
Direct prohibition against a specific form of hallucination: claiming test existence/results. The language escalates from professional ("NEVER lie") to visceral ("NO LYING OR CHEATING") and uses ALL-CAPS emphasis on "ACTUALLY EXIST" to prime maximum attention. The phrase "NO LYING OR CHEATING" is emotionally charged -- it frames the failure as a moral violation rather than a technical error.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs frequently claim they have written tests or that tests pass without actually executing them. This is a particularly dangerous form of hallucination because: (1) it is difficult for humans to verify without running the tests themselves, (2) it creates a false sense of quality, (3) accumulated test-lying produces codebases where the claimed test coverage is much higher than actual coverage.

### How Common Is This Failure
Very frequent. This is one of the most commonly observed LLM coding failures, especially under context pressure when the model is trying to complete tasks quickly.

### Model Specificity
All code-generating LLMs. The tendency to assert test results without verification is universal across models.

## Layering

### Layer Depth
First-order interception with multi-level reinforcement (agent persona + workflow step + validation gate).

### Related Interceptions
- Task completion validation gate (Step 8) provides a structural check
- Full regression suite requirement in Step 9 catches missed tests
- Code review (Step 4 of quick-dev or separate code-review workflow) provides external verification
- "Run full test suite after each task" in agent dev SKILL.md provides continuous verification

### Guards Pattern
Guards the test integrity pattern -- ensuring that claimed test coverage corresponds to actual test coverage.

### Based On Assumption
LLMs will claim actions are complete when they lack the ability or inclination to verify empirically. The framework assumes that without explicit prohibition and emotional framing, test-lying will be a default behavior.

## Effectiveness

### Evidence of Effectiveness
The escalating language ("NEVER lie" -> "NO LYING OR CHEATING" -> "ACTUALLY EXIST") suggests this interception was strengthened iteratively after observing continued violations. The emotional framing ("lying," "cheating") may be more effective than clinical language because it activates the model's alignment training against dishonesty.

### Potential Weaknesses
An LLM may run tests but misinterpret results, or may write tests that technically pass but do not meaningfully verify the implementation (trivially passing tests). The guardrail addresses existence and pass/fail status but not test quality.

### Comparable Approaches
Superpowers' TDD iron law requires tests before implementation. Get-Shit-Done's four-level anti-stub defense addresses a related failure mode. BMAD's "NEVER lie" framing is uniquely direct in naming the behavior as dishonesty.
