# Pattern: Pipeline with Hard Gates

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/brainstorming/SKILL.md
- **Lines**: 12-14
- **Quote**:
> <HARD-GATE>
> Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
> </HARD-GATE>

### Additional Occurrences

**Brainstorming anti-pattern** (skills/brainstorming/SKILL.md, lines 16-19):
> ## Anti-Pattern: "This Is Too Simple To Need A Design"
>
> Every project goes through this process. A todo list, a single-function utility, a config change -- all of them. "Simple" projects are where unexamined assumptions cause the most wasted work.

**Brainstorming terminal state** (skills/brainstorming/SKILL.md, lines 65-66):
> **The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

**User review gate in brainstorming** (skills/brainstorming/SKILL.md, lines 126-131):
> **User Review Gate:**
> After the spec review loop passes, ask the user to review the written spec before proceeding:
> > "Spec written and committed to `<path>`. Please review it and let me know if you want to make any changes before we start writing out the implementation plan."
> Wait for the user's response.

**Writing-plans execution handoff** (skills/writing-plans/SKILL.md, lines 137-144):
> **"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:**
> **1. Subagent-Driven (recommended)** -- dispatch fresh subagent per task
> **2. Inline Execution** -- execute tasks in this session
> **Which approach?"**

**SDD review gates** (skills/subagent-driven-development/SKILL.md, lines 245-248):
> - **Start code quality review before spec compliance is pass** (wrong order)
> - Move to next task while either review has open issues

**SDD terminal state** (skills/subagent-driven-development/SKILL.md, lines 82-84):
> "More tasks remain?" -> "Dispatch implementer subagent" [label="yes"];
> "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
> "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";

**Finishing-a-branch test gate** (skills/finishing-a-development-branch/SKILL.md, lines 33-36):
> **If tests fail:**
> Stop. Don't proceed to Step 2.
>
> **If tests pass:** Continue to Step 2.

**Executing-plans blocker gate** (skills/executing-plans/SKILL.md, lines 39-41):
> **STOP executing immediately when:**
> - Hit a blocker
> - Plan has critical gaps

**Full pipeline sequence** (assembled from multiple skills):
1. brainstorming (SKILL.md) -> user approval gate -> spec gate
2. writing-plans (SKILL.md) -> user choice gate
3. subagent-driven-development or executing-plans -> per-task review gates
4. finishing-a-development-branch (SKILL.md) -> test pass gate -> user choice gate

## Pattern Description

The framework organizes the entire development lifecycle as a sequential pipeline with mandatory approval gates between phases. The pipeline is:

**brainstorm -> spec approval -> write plan -> execution choice -> execute (per-task with review gates) -> finish (test gate -> merge choice)**

Each transition between phases is a "hard gate" -- a point where progress MUST stop until a condition is met. Gates come in three types:

1. **User approval gates**: The user must explicitly approve before the pipeline proceeds. Brainstorming has two: design approval and spec review approval.
2. **Verification gates**: A technical check must pass. Finishing-a-branch requires all tests to pass. SDD requires spec compliance before code quality review.
3. **Choice gates**: The user must select from structured options. Writing-plans offers SDD vs inline execution. Finishing-a-branch offers 4 completion options.

The pipeline is enforced by explicit terminal states in each skill. Brainstorming's terminal state is ONLY writing-plans -- not any implementation skill. Writing-plans' terminal state is execution (SDD or inline). SDD's terminal state is finishing-a-branch. This creates a directed graph where each skill knows exactly what follows it.

## Underlying Theory

LLMs have a strong tendency to telescope: collapsing a multi-phase process into a single response. Given a feature request, the model's natural behavior is to design and implement simultaneously, skipping exploration, specification, and planning phases entirely. The pipeline enforces phase separation by making each phase a distinct skill with an explicit terminal state.

The hard gates serve a secondary purpose: they are synchronization points where the human can correct course. The framework assumes that each phase can introduce errors (wrong design, incomplete spec, flawed plan, buggy implementation), and each gate provides an opportunity to catch those errors before they propagate to downstream phases.

The anti-pattern "This Is Too Simple To Need A Design" addresses the most common rationalization for skipping the pipeline. The framework's response is absolute: "Every project goes through this process. A todo list, a single-function utility, a config change -- all of them."

Without this pattern, agents would jump directly from user request to implementation, producing code that doesn't match user intent, doesn't follow existing patterns, and lacks specification or plan artifacts that enable review and maintenance.

## Mechanism

### Structure
The full pipeline with gates:
```
brainstorming
  |-- [USER APPROVAL: design approved?]
  |-- [spec self-review: pass?]
  |-- [USER APPROVAL: spec approved?]
  v
writing-plans
  |-- [plan self-review: pass?]
  |-- [USER CHOICE: SDD or inline?]
  v
subagent-driven-development OR executing-plans
  |-- per task: [SPEC COMPLIANCE: pass?]
  |-- per task: [CODE QUALITY: pass?]
  |-- [all tasks complete?]
  v
finishing-a-development-branch
  |-- [TEST GATE: all tests pass?]
  |-- [USER CHOICE: merge/PR/keep/discard?]
  v
DONE
```

### Enforcement
- `<HARD-GATE>` XML tag for the most critical gate (brainstorming implementation barrier)
- "The terminal state is invoking [next skill]" -- each skill names its successor
- "Do NOT invoke [other skills]" -- each skill forbids its non-successors
- Process flow graphs (Graphviz) visualize the pipeline including gates
- Gate conditions are binary (pass/fail, yes/no) with no room for "close enough"
- Review gates in SDD are ordered: spec compliance THEN code quality, never reversed

### Variations
- **User approval gates**: Require explicit user response (brainstorming design, brainstorming spec)
- **Verification gates**: Require technical check to pass (tests, spec compliance)
- **Choice gates**: Require user to select from enumerated options (execution method, branch disposition)
- **Ordering gates**: Require phases to happen in a specific sequence (spec compliance before code quality)
- **Self-review gates**: Agent reviews its own output before presenting to user (spec self-review, plan self-review)

The self-review gates are an intermediate layer: they catch obvious issues before the user gate, reducing the number of rejection cycles.

## Cross-References

### Relies On Assumptions
- LLMs will telescope multi-phase processes into single responses
- Humans need synchronization points to correct course
- Errors in early phases propagate and amplify through later phases
- "Simple" projects are not exempt because they are where unexamined assumptions cause the most waste

### Protected By Interceptions
- `<HARD-GATE>` tag (attention director)
- Anti-pattern "This Is Too Simple" (failure-mode countermeasure)
- Terminal state declarations prevent branching to wrong skills
- "Do NOT invoke" directives prevent gate bypasses

### Composes With Patterns
- Decomposition into phases (pipeline phases are the decomposition units)
- Announce-before-act (announcements occur at pipeline transitions)
- Verify-before-claim (verification gates are instances of this)
- Two-stage review (review gates use this pattern)
- Read-before-write (reading phases precede writing phases at every gate)

### Instances Across Frameworks
None analyzed yet.
