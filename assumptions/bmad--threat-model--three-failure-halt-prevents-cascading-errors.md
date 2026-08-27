# Assumption: Three Consecutive Failures Indicate a Systemic Problem Requiring Human Intervention

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 285
- **Quote**:
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 283-286
> <action if="new dependencies required beyond story specifications">HALT: "Additional dependencies need user approval"</action>
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>
> <action if="required configuration is missing">HALT: "Cannot proceed without necessary configuration files"</action>

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 40
> Increment `{specLoopIteration}` on each loopback. If it exceeds 5, HALT and escalate to the human.

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 61
> Limit to 2 fix passes maximum.

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md, Lines 34-35
> - HALT if zero findings — this is suspicious, re-analyze or ask for guidance

## The Assumption

BMAD assumes that consecutive failures indicate a systemic problem that the agent cannot solve autonomously, and that bounded retry with escalation is the correct response. The dev-story workflow halts after 3 consecutive failures. The quick-dev review loop halts after 5 iterations (spec-loop-back limit). The distillator limits fix passes to 2. The adversarial review even halts on zero findings, treating the absence of problems as suspicious. These are all instances of a common pattern: bounded retry followed by human escalation.

## Why This Is an Assumption

The specific thresholds (3 failures, 5 loopbacks, 2 fix passes) are judgment calls without cited empirical basis. The opposite assumption would be that agents should persist longer (higher thresholds) or that any single failure should trigger escalation (threshold of 1). The claim that 3 consecutive failures indicates a systemic problem rather than bad luck assumes failures are not independent events -- that each failure makes the next more likely, indicating a fundamental misunderstanding rather than a transient error. This cascade model of failure is a specific theoretical position.

## Implications

The bounded retry pattern prevents infinite loops and unbounded cost, but may cause premature escalation for genuinely hard problems where 3-5 attempts are not enough. The distillator's 2-fix-pass limit is notably conservative, potentially leaving gaps in distillation quality. The adversarial review's zero-finding halt creates a "damned if you do, damned if you don't" situation: too many findings triggers triage, but zero findings triggers suspicion. This reveals the framework's deep distrust of agent output: neither extreme (too many issues or too few) is trusted without scrutiny.

## Dependencies and Conflicts

### Depends On
- Consecutive failures genuinely indicate systemic problems
- The specific thresholds are appropriate for the task complexity
- Human intervention can resolve what agents cannot
- Halting is preferable to continued incorrect execution

### Conflicts With
- Frameworks that encourage agents to persist through difficulty
- High-autonomy approaches where agents self-diagnose and recover
- The assumption that agents learn from failures within a session

### Related Patterns
- 3-failure HALT in dev-story
- 5-iteration spec loop limit in quick-dev
- 2-fix-pass limit in distillation
- Zero-finding suspicion in adversarial review
- HALT-and-escalate pattern across all workflows

### Related Interceptions
- Bounded retry as anti-infinite-loop interception
- HALT-and-escalate as cascade-prevention interception

### Theory Linkage
- Consecutive failures as evidence of systemic misunderstanding
- Bounded autonomy: agents have limited self-correction capacity
