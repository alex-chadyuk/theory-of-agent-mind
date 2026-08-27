# Pattern: Read-Before-Write

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/brainstorming/SKILL.md
- **Lines**: 22-25
- **Quote**:
> 1. **Explore project context** -- check files, docs, recent commits
> 2. **Offer visual companion** (if topic will involve visual questions)
> 3. **Ask clarifying questions** -- one at a time, understand purpose/constraints/success criteria
> 4. **Propose 2-3 approaches** -- with trade-offs and your recommendation

Step 1 (explore context) MUST precede step 4 (propose approaches). Reading comes before writing/proposing.

### Additional Occurrences

**Brainstorming existing codebase rule** (skills/brainstorming/SKILL.md, lines 101-105):
> **Working in existing codebases:**
> - Explore the current structure before proposing changes. Follow existing patterns.
> - Where existing code has problems that affect the work, include targeted improvements as part of the design

**Writing-plans file structure mapping** (skills/writing-plans/SKILL.md, lines 26-35):
> ## File Structure
> Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.
> - Design units with clear boundaries and well-defined interfaces.
> - In existing codebases, follow established patterns.

**Executing-plans load and review** (skills/executing-plans/SKILL.md, lines 18-22):
> ### Step 1: Load and Review Plan
> 1. Read plan file
> 2. Review critically - identify any questions or concerns about the plan
> 3. If concerns: Raise them with your human partner before starting

**SDD plan extraction** (skills/subagent-driven-development/SKILL.md, line 61):
> "Read plan, extract all tasks with full text, note context, create TodoWrite"

The controller reads and extracts the entire plan before dispatching any subagent.

**Spec compliance review** (skills/subagent-driven-development/spec-reviewer-prompt.md, lines 22-30):
> **DO NOT:**
> - Take their word for what they implemented
> - Trust their claims about completeness
>
> **DO:**
> - Read the actual code they wrote
> - Compare actual implementation to requirements line by line

**Code review response** (skills/receiving-code-review/SKILL.md, lines 24-26):
> 1. READ: Complete feedback without reacting
> 2. UNDERSTAND: Restate requirement in own words (or ask)
> 3. VERIFY: Check against codebase reality

**Using-superpowers red flag** (skills/using-superpowers/SKILL.md, lines 83-84):
> | "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
> | "I can check git/files quickly" | Files lack conversation context. Check for skills. |

**Git worktrees baseline verification** (skills/using-git-worktrees/SKILL.md, lines 126-135):
> ### 4. Verify Clean Baseline
> Run tests to ensure worktree starts clean.
> **If tests fail:** Report failures, ask whether to proceed or investigate.
> **If tests pass:** Report ready.

## Pattern Description

The framework enforces information gathering as a mandatory precondition for action across every skill. Before designing, explore the codebase. Before implementing, map the file structure. Before executing a plan, read and review it critically. Before reviewing code, read the actual implementation. Before responding to feedback, read all of it without reacting.

The pattern is hierarchical:
- **Macro-level**: Brainstorming explores context before asking questions. Plans map file structures before defining tasks.
- **Meso-level**: Each skill's process starts with a reading/loading phase. Executing-plans begins with "Load and Review Plan."
- **Micro-level**: Code reviewers must "Read the actual code" before judging. Feedback receivers must "READ: Complete feedback without reacting."

The pattern also applies to the controller in SDD: the controller reads the entire plan and extracts all tasks before dispatching any subagent. This is not just about reading the current task -- it is about maintaining a complete mental model of the plan.

## Underlying Theory

LLMs have a strong bias toward generating output. Given a task, they tend to immediately begin producing a response rather than first gathering information. This leads to solutions that are plausible but disconnected from the actual state of the codebase, the actual content of a plan, or the actual meaning of feedback.

The framework treats reading as a skill that must be explicitly mandated, not a behavior that occurs naturally. "Explore the current structure before proposing changes" is stated as a rule, not an assumption. This suggests the framework's designers observed that agents consistently skip the exploration phase when not explicitly instructed to read first.

Without this pattern, agents propose designs that ignore existing code patterns, execute plans without understanding them, review code by trusting reports instead of reading implementation, and respond to feedback before fully processing it.

## Mechanism

### Structure
1. Identify the action the LLM is about to take (design, implement, review, respond)
2. Define what must be read/explored BEFORE that action
3. State the reading requirement as a mandatory first step
4. Gate the action on completion of reading

### Enforcement
- Numbered checklists where reading is step 1 (brainstorming, executing-plans)
- Explicit distrust rules: "Do Not Trust the Report" (spec reviewer)
- Red flags for premature action: "Let me explore the codebase first" is redirected, not banned -- the framework redirects it to use skills that structure the exploration
- Process flow graphs show reading as the entry node
- TodoWrite tracking makes the reading phase visible as a tracked task

### Variations
- **Brainstorming**: Explore project context (files, docs, recent commits)
- **Writing-plans**: Map file structure before defining tasks
- **Executing-plans**: Load and review plan critically before executing
- **SDD controller**: Extract all tasks with full text before dispatching any
- **Spec reviewer**: Read actual code, not implementer's report
- **Code review reception**: Read complete feedback without reacting
- **Git worktrees**: Verify clean baseline before starting work

The spec reviewer variation is particularly aggressive: it explicitly instructs the reviewer to distrust the implementer's report and verify everything by reading code. This is read-before-write applied to the trust boundary between agents.

## Cross-References

### Relies On Assumptions
- LLMs default to generating output rather than gathering information
- Reading must be explicitly mandated, not assumed
- Exploration produces better designs than immediate generation
- Existing codebases have patterns that should be followed

### Protected By Interceptions
- Red flags catch "Let me explore first" (redirects to skill-guided exploration)
- "Do Not Trust the Report" (behavioral guardrail for reviewers)
- Numbered checklists enforce ordering

### Composes With Patterns
- Decomposition into phases (reading is always the first phase)
- Pipeline with hard gates (reading phases gate subsequent action phases)
- Verify-before-claim (verification is a specialized form of reading-before-claiming)
- Context isolation by design (SDD controller reads on behalf of subagents)

### Instances Across Frameworks
None analyzed yet.
