# Pattern: HALT as Circuit Breaker

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 283-286
- **Quote**:
> <action if="new dependencies required beyond story specifications">HALT: "Additional dependencies need user approval"</action>
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>
> <action if="required configuration is missing">HALT: "Cannot proceed without necessary configuration files"</action>

### Additional Occurrences
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, line 171: "HALT: 'Cannot develop story without access to story file'"
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, line 172: "If incomplete task or subtask requirements ambiguous: ASK user to clarify or HALT"
- src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 45-46: "If you must ask questions, ask them as a numbered list. When the human replies, verify that every single numbered question was answered. If any were ignored, HALT and re-ask only the missing questions."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, line 19: "If intent gaps exist, do not fantasize, do not leave open questions, HALT and ask the human."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 40-42: "Increment {specLoopIteration} on each loopback. If it exceeds 5, HALT and escalate to the human."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 31-32: "If a finding is caused by this change but too significant for a trivial patch, HALT and present it to the human for decision before proceeding."
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 17-18: "If subagents are not available, generate prompt files... and HALT. Ask the user to run each in a separate session."
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 42-43: "If the diff is empty... HALT and tell the user there is nothing to review."
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 406-409: Completion HALTs: "If any task is incomplete: HALT", "If regression failures exist: HALT", "If File List is incomplete: HALT", "If definition-of-done validation fails: HALT"

## Pattern Description

BMAD uses HALT conditions as circuit breakers — unplanned interruptions that fire only when the agent encounters a situation it cannot resolve autonomously. These are categorically different from checkpoints (planned approval points) and menus (user-choice interfaces). HALTs serve as the boundary between "safe to automate" and "needs human judgment."

The HALT conditions cluster into four categories:
1. **Scope expansion**: New dependencies, ambiguous requirements (the agent would need to make judgmental decisions)
2. **Capability failure**: Consecutive failures, empty inputs (the agent has exhausted its ability to proceed)
3. **Missing prerequisites**: Configuration files, story files, valid diffs (the agent lacks necessary inputs)
4. **Escalation caps**: Spec loop exceeding 5 iterations, significant review findings (infinite-loop prevention)

Notably, HALT conditions are concentrated in the implementation and review phases — precisely where checkpoints are sparse. They function as the safety net that enables continuous execution: the framework can grant broad autonomy because the circuit breakers will fire if the agent gets into trouble.

## Underlying Theory

Agents are reliable executors of well-specified work but unreliable judges of scope and ambiguity. The HALT conditions encode this theory: the agent is trusted to write code, run tests, refactor, and validate acceptance criteria (all mechanical tasks), but not trusted to decide whether a new dependency is acceptable, whether ambiguous requirements should be interpreted one way or another, or whether to keep trying after repeated failures.

The escalation caps (spec loop at 5, one-shot significant findings) encode a separate theory: even well-designed automated loops can get stuck, and time-limited HALT conditions prevent the agent from consuming unbounded resources on a problem that needs human intervention.

## Mechanism

### Structure
Four categories of HALT conditions:

**Scope expansion (judgment required):**
- New dependencies beyond story spec → HALT for approval
- Ambiguous requirements → ASK or HALT
- Significant review finding in one-shot → HALT for human decision
- Intent gaps → HALT, do not fantasize

**Capability failure (agent stuck):**
- 3 consecutive implementation failures → HALT and request guidance
- Story file inaccessible → HALT
- Empty diff → HALT

**Missing prerequisites (inputs absent):**
- Required configuration missing → HALT
- Spec file missing → HALT
- Subagents unavailable → generate fallback artifacts and HALT

**Escalation caps (loop prevention):**
- Spec loop > 5 iterations → HALT and escalate
- Unanswered questions → re-ask missing questions, HALT if still ignored

### Enforcement
HALT instructions use imperative language with specific error messages: "HALT: 'Additional dependencies need user approval'", "HALT: 'Cannot proceed without necessary configuration files'". The dev-story workflow uses XML-like conditional actions: `<action if="condition">HALT</action>`. These are embedded inline in the workflow, not as separate validation layers.

### Variations
- **Implementation HALTs**: Narrow (3 conditions) — scope expansion, capability failure, missing prerequisites
- **Planning HALTs**: Frequent (5+ conditions) — intent gaps, scope decisions, unanswered questions
- **Review HALTs**: Mixed — subagent unavailability, significant findings, escalation caps
- **Completion HALTs**: Gate-like — regression failures, incomplete tasks, DoD failures

## Cross-References

### Relies On Assumptions
- Agents are reliable executors but unreliable judges (judgment vs. execution boundary)
- Well-specified tasks have predictable failure modes that can be enumerated
- Three HALT conditions are sufficient to catch implementation problems
- Humans can be interrupted efficiently when HALTs fire (not frequently enough to be disruptive)

### Protected By Interceptions
- HALTs are themselves the interception mechanism — they interrupt autonomous execution when the agent encounters a situation outside its competence boundary.

### Composes With Patterns
- Continuous execution between checkpoints (HALTs are the safety net that enables continuous execution)
- Checkpoint distribution asymmetry (HALTs fill the checkpoint gaps in implementation phases)
- Asymmetric validation rigor (pre-implementation validation reduces the frequency of HALT triggers)

### Instances Across Frameworks
- **Superpowers**: Uses uncertainty escalation as a similar mechanism — when the agent is uncertain, it escalates to the user. However, Superpowers' escalation is continuous (check at every step) rather than conditional (fire only on specific triggers). Superpowers' delete-and-restart pattern is an extreme HALT: when the agent is stuck, it discards work and starts over rather than asking for help.
- **Get-Shit-Done**: GSD's deviation rules serve a similar function — the agent has explicit rules about when to deviate from the plan and when to stop. GSD's plan-check-replan loop catches similar problems but at natural task boundaries rather than through inline HALT conditions. GSD is structurally more conservative: it builds in regular check points (every 2-3 tasks), while BMAD lets the agent run freely with exception-based interrupts.

### Theory Linkage
HALT-as-circuit-breaker applies the fail-fast principle from distributed systems: when the agent detects a condition it cannot handle, it stops immediately rather than proceeding with degraded judgment. The narrow enumeration of HALT conditions reflects a deliberate engineering choice — the framework defines the agent's competence boundary and makes everything outside that boundary trigger an immediate stop.

## Economic Attributes
- **Cost Tier**: low (HALTs are cheap to implement — they are conditional checks, not validation workflows)
- **When to Skip**: When human availability is limited and the cost of waiting for human input exceeds the cost of the agent making a judgment call. In such cases, the user might override HALTs by providing broader permissions upfront.
- **Tradeoff**: HALTs sacrifice automation throughput for safety. Each HALT requires human attention and introduces latency. The framework minimizes this cost by keeping HALTs narrow (only 3 in implementation) and exception-based (they fire rarely if planning was done well). The economic bet is that the cost of a few HALTs is far less than the cost of the agent making bad judgment calls about scope expansion, ambiguous requirements, or persistent failures.
