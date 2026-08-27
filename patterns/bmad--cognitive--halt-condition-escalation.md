# Pattern: HALT Condition Escalation

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 284-286
- **Quote**:
> <action if="new dependencies required beyond story specifications">HALT: "Additional dependencies need user approval"</action>
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>
> <action if="required configuration is missing">HALT: "Cannot proceed without necessary configuration files"</action>

### Additional Occurrences

**Story file inaccessibility** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, line 171):
> <action if="story file inaccessible">HALT: "Cannot develop story without access to story file"</action>

**Anti-premature-stopping** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 10-11):
> - Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries". Continue in a single execution until the story is COMPLETE [...] UNLESS a HALT condition is triggered or the USER gives other instruction.
> - Do NOT schedule a "next session" or request review pauses unless a HALT condition applies.

**Quick-dev spec loop limit** (src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 40):
> Increment `{specLoopIteration}` on each loopback. If it exceeds 5, HALT and escalate to the human.

**Quick-dev intent gaps** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, line 18):
> If intent gaps exist, do not fantasize, do not leave open questions, HALT and ask the human.

**Adversarial review zero findings** (src/core-skills/bmad-review-adversarial-general/SKILL.md, lines 34-35):
> - HALT if zero findings -- this is suspicious, re-analyze or ask for guidance
> - HALT if content is empty or unreadable

**Quick-dev step-01 unanswered questions** (src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 45):
> When the human replies, verify that every single numbered question was answered. If any were ignored, HALT and re-ask only the missing questions before proceeding. Keep looping until intent is clear enough to implement.

**Correct course missing documents** (src/bmm-skills/4-implementation/bmad-correct-course/workflow.md, lines 91-93):
> <action if="change trigger is unclear">HALT: "Cannot navigate change without clear understanding of the triggering issue."</action>
> <action if="core documents are unavailable">HALT: "Need access to project documents..."</action>

## Pattern Description

BMAD uses HALT conditions as a structured mechanism for uncertainty escalation. When an agent encounters a situation it cannot resolve autonomously -- missing information, ambiguous requirements, repeated failures, or suspicious results -- it must stop execution and transfer control to the human rather than proceeding with assumptions.

The pattern has a critical dual nature:
1. **Legitimate HALTs**: Missing dependencies, ambiguous specs, 3 consecutive failures, loop limits exceeded, zero review findings
2. **Illegitimate stops**: "Milestones," "significant progress," "session boundaries," "next session scheduling"

This distinction is explicitly enforced: the dev-story workflow dedicates two `<critical>` tags to preventing the agent from stopping for illegitimate reasons while mandating stops for legitimate HALT conditions.

## Underlying Theory

LLMs exhibit two opposing failure modes that must be simultaneously addressed:
1. **Premature stopping**: Agents stop too early, declaring "significant progress" or proposing to "continue in the next session," when they should continue working
2. **Reckless continuation**: Agents continue past problems, making assumptions or fabricating solutions rather than acknowledging uncertainty

BMAD resolves this tension by defining an explicit taxonomy of when to stop (HALT conditions) and when not to stop (everything else). The 3-failure HALT is particularly calibrated -- one or two failures are expected during implementation and should be recovered from, but three consecutive failures suggest a systemic problem requiring human intervention.

## Mechanism

### Structure
HALT conditions fall into categories:
- **Missing preconditions**: File not found, config missing, documents unavailable
- **Ambiguity**: Intent gaps, unclear requirements, unanswered questions
- **Repeated failure**: 3 consecutive implementation failures
- **Loop limits**: Spec revision loop exceeds 5 iterations
- **Suspicious results**: Zero findings in adversarial review
- **Scope boundary**: New dependencies beyond story specifications

### Enforcement
- Explicit `HALT` directives with quoted messages in workflow XML
- `<critical>` tags for anti-premature-stopping rules
- "Do NOT fantasize, do not leave open questions" prevents gap-filling
- "Keep looping until intent is clear enough to implement" prevents proceeding with incomplete information
- Counter-based limits (3 failures, 5 loop iterations) prevent infinite retry

### Variations
- **Dev-story**: Binary HALT/continue with explicit anti-premature-stop language
- **Quick-dev**: Graduated escalation with spec loop counting and human-in-the-loop gates
- **Adversarial review**: Inverted HALT -- stops on ABSENCE of findings (zero findings is suspicious)
- **Correct course**: Precondition HALTs that prevent workflow entry without required inputs

## Cross-References

### Relies On Assumptions
- LLMs exhibit both premature stopping and reckless continuation
- 3 consecutive failures is an appropriate threshold for systemic problems
- 5 spec loop iterations is an appropriate limit before human escalation
- Zero review findings on non-trivial content indicates process failure

### Protected By Interceptions
- Anti-premature-stopping `<critical>` rules prevent false stops
- "Do not fantasize" prevents gap-filling when HALTs should trigger
- Loop counters prevent infinite retries that consume resources without progress

### Composes With Patterns
- Step-file sequential reasoning (HALTs are checkpoints within steps)
- Verify-before-claim (failed verification triggers HALT)
- Red-green-refactor cycle (3-failure HALT within implementation)
- Spec revision loop (5-iteration HALT within review)

### Instances Across Frameworks
- **Superpowers**: uncertainty-escalation uses a similar concept but with less precise thresholds and no anti-premature-stopping complement
- **Get-Shit-Done**: checkpoint-pause-protocol has explicit checkpoint gates but does not distinguish between legitimate and illegitimate stops as sharply
- BMAD is unique in explicitly addressing both failure modes (stopping too early AND continuing too long) with complementary rules in the same workflow
