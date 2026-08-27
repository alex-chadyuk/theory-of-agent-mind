# Pattern: Continuous Execution Between Checkpoints

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 289-291
- **Quote**:
> Execute continuously without pausing until all tasks/subtasks are complete or explicit HALT condition
> Do NOT propose to pause for review until Step 9 completion gates are satisfied

### Additional Occurrences
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 10-11: "Absolutely DO NOT stop because of 'milestones', 'significant progress', or 'session boundaries'. Continue in a single execution until the story is COMPLETE (all ACs satisfied and all tasks/subtasks checked) UNLESS a HALT condition is triggered or the USER gives other instruction."
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 12: "Do NOT schedule a 'next session' or request review pauses unless a HALT condition applies. Only Step 6 decides completion."
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 283-285: HALT conditions are narrow and specific: "new dependencies required beyond story specifications", "3 consecutive implementation failures", "required configuration is missing."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, lines 27-29: Quick Dev implementation similarly hands to sub-agent: "Hand {spec_file} to a sub-agent/task and let it implement."
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 264-265: Red-green-refactor cycle runs continuously: "Write FAILING tests first → Implement MINIMAL code → Run tests → Improve code structure."

## Pattern Description

BMAD's dev-story workflow mandates continuous, uninterrupted execution from the first incomplete task through story completion. The agent is explicitly forbidden from pausing at milestones, scheduling "next sessions," or requesting review pauses — behaviors that LLMs commonly exhibit. The only interruptions allowed are three narrow HALT conditions (unapproved dependencies, consecutive failures, missing configuration) and explicit user override. This creates long automation runs where the agent works through an entire story's tasks/subtasks without human intervention.

The contrast with planning phases is stark: planning workflows are checkpoint-heavy (spec approval, scope decisions, readiness gates), while implementation runs freely between a few narrow circuit breakers. The framework treats implementation as a "safe to automate" zone once the planning artifacts are validated, and treats planning as a "needs human judgment" zone where every decision point requires approval.

## Underlying Theory

Once a story has passed through the validation funnel (PRD → Architecture → Epics/Stories → Readiness Check → Story Creation → Story Validation), the remaining work is mechanical execution against a well-specified task list. The framework believes that at this point, human interruption adds latency without value — the agent has all the context it needs from the story file, and pausing mid-implementation risks losing that context.

The three HALT conditions encode the framework's model of what can go wrong during implementation: scope expansion (new dependencies), capability failure (3 consecutive failures suggesting the task is beyond the agent's ability), and missing prerequisites (configuration). Everything else — test failures, refactoring decisions, file organization — is within the agent's competence to handle continuously.

The anti-patterns ("DO NOT stop because of milestones") reveal hard-won experience: LLMs tend to pause prematurely, proposing artificial stopping points that fragment implementation and waste context.

## Mechanism

### Structure
1. Story file contains complete task/subtask list with acceptance criteria
2. Agent executes red-green-refactor cycle for each task continuously
3. After each task completion: validate → mark complete → check for more tasks → continue
4. Three HALT conditions as circuit breakers:
   - New dependencies beyond story spec
   - 3 consecutive implementation failures
   - Missing required configuration
5. Story completion triggers final validation and status update

### Enforcement
Multiple redundant instructions enforce continuous execution:
- "Execute continuously without pausing"
- "DO NOT stop because of 'milestones', 'significant progress', or 'session boundaries'"
- "Do NOT schedule a 'next session'"
- "Do NOT propose to pause for review until Step 9 completion gates are satisfied"
- "Only Step 6 decides completion"

The repetition across critical rules, role description, and step instructions suggests this is a behavior the framework has struggled to enforce reliably.

### Variations
- **Fresh implementation**: Full continuous execution from first task to completion
- **Post-review continuation**: Resumes after code review with review follow-up tasks prioritized, then continues with remaining regular tasks — same continuous execution model
- **Quick Dev**: Implementation step delegates to sub-agent, which executes continuously within its scope
- **One-shot**: Simplest form — implement directly, no task decomposition needed

## Cross-References

### Relies On Assumptions
- Well-validated planning artifacts make implementation decisions mechanical (not judgmental)
- LLMs tend to pause prematurely at artificial stopping points (behavior to suppress)
- Context loss from pausing mid-implementation is more costly than the value of human review at intermediate points
- Three HALT conditions are sufficient to catch genuine problems

### Protected By Interceptions
- HALT on new dependencies (prevents uncontrolled scope expansion)
- HALT on 3 consecutive failures (prevents infinite failure loops)
- HALT on missing configuration (prevents builds on invalid foundations)
- Task completion validation gates (each task verified before proceeding)

### Composes With Patterns
- Asymmetric validation rigor (heavy pre-implementation validation enables light implementation oversight)
- Three-layer adversarial review (review happens after completion, not during)
- Step-file micro-architecture (story file provides complete execution context)

### Instances Across Frameworks
- **Superpowers**: Uses a fundamentally different model — verify-before-claim and announce-before-act patterns mean the agent checks in frequently during implementation. Superpowers does not trust the agent to execute continuously; it requires ongoing verification at each step.
- **Get-Shit-Done**: GSD's checkpoint-pause protocol allows pauses between tasks but not within them. This is a middle ground: GSD trusts continuous execution within a task but provides natural pause points between tasks. BMAD goes further — no pauses between tasks either, only at story completion. GSD's context budget estimation also naturally fragments work into smaller units (2-3 tasks per plan), while BMAD's story structure can contain many more tasks executed in a single run.

### Theory Linkage
This pattern applies the principle of "make the safe thing easy and the dangerous thing hard" to automation boundaries. By front-loading validation rigor in Phases 2-3, the framework makes it safe to grant broad autonomy in Phase 4. The continuous execution mandate is the economic payoff of the earlier investment in planning validation — if you already validated everything, why pause during execution?

## Economic Attributes
- **Cost Tier**: medium (continuous execution uses more context than fragmented sessions but avoids the overhead of re-establishing context across sessions)
- **When to Skip**: When the story is poorly defined (HALTs will trigger), when the user wants to observe implementation in real-time, or when the task requires ongoing human judgment about design decisions not captured in the story file.
- **Tradeoff**: Continuous execution maximizes throughput (no pauses, no context re-establishment) but sacrifices human oversight during implementation. Bugs discovered only at review time may require more rework than bugs caught mid-implementation. The framework accepts this tradeoff because it believes the planning validation funnel catches most design-level errors, leaving only mechanical bugs for the review phase to find.
