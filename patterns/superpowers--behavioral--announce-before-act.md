# Pattern: Announce-Before-Act

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 55-56
- **Quote**:
> "Announce: 'Using [skill] to [purpose]'" [shape=box];

This is a node in the skill flow graph. After invoking a skill, the agent must announce which skill it is using and why before following the skill's instructions.

### Additional Occurrences

**Writing-plans announcement** (skills/writing-plans/SKILL.md, line 14):
> **Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Git worktrees announcement** (skills/using-git-worktrees/SKILL.md, line 14):
> **Announce at start:** "I'm using the using-git-worktrees skill to set up an isolated workspace."

**Finishing-a-branch announcement** (skills/finishing-a-development-branch/SKILL.md, line 10):
> **Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

**Executing-plans announcement** (skills/executing-plans/SKILL.md, line 12):
> **Announce at start:** "I'm using the executing-plans skill to implement this plan."

**SDD example workflow** (skills/subagent-driven-development/SKILL.md, line 129):
> ```
> You: I'm using Subagent-Driven Development to execute this plan.
> ```

**Brainstorming one-question-at-a-time** (skills/brainstorming/SKILL.md, line 77):
> Only one question per message - if a topic needs more exploration, break it into multiple questions

While not an "announcement" per se, this is a related transparency pattern: each message has one purpose, visible to the user.

**Brainstorming design presentation** (skills/brainstorming/SKILL.md, lines 87-88):
> - Once you believe you understand what you're building, present the design
> - Ask after each section whether it looks right so far

Each design section is presented and approved before the next. The user sees each step as it happens.

## Pattern Description

The framework requires the agent to announce which skill it is activating and what purpose it serves before taking any action. This creates a visible audit trail of the agent's decision-making process. The announcement is not optional commentary -- it is a mandatory first step in the skill invocation process, defined in the skill flow graph as a discrete node between "Invoke Skill tool" and "Follow skill exactly."

The announcement template is always: "I'm using the [skill-name] skill to [purpose]." This standardized format serves two purposes: it commits the agent to a specific skill (making later abandonment visible) and it communicates the purpose to the user (enabling correction if the skill is wrong for the situation).

## Underlying Theory

LLMs can take complex, opaque actions that are difficult for users to monitor or redirect. Without announcements, the user cannot distinguish between the agent following a prescribed process and the agent improvising. The announcement pattern solves this by making the agent's process selection visible at the moment of decision, before any work is done.

The pattern also serves as a commitment mechanism for the agent itself. By announcing "I'm using TDD," the agent makes a public commitment that it can be held to. This leverages the LLM's tendency to maintain consistency with its own stated positions.

Without this pattern, agents would silently enter and exit skills, making it impossible for users to know what process is being followed, whether the right skill was chosen, or whether the skill was actually followed versus merely invoked and then ignored.

## Mechanism

### Structure
1. Agent determines a skill applies
2. Agent invokes the skill (loads it)
3. Agent announces: "I'm using [skill-name] to [purpose]"
4. Agent follows the skill

The announcement is positioned AFTER loading the skill (so the agent knows what it is) and BEFORE following it (so the user can redirect if needed).

### Enforcement
- Skill flow graph in using-superpowers places announcement as a mandatory node
- Multiple skills include "**Announce at start:**" directives with exact phrasing
- The standardized format makes the presence or absence of announcement easily detectable
- TodoWrite integration: skills with checklists require tracked items, making the process visible

### Variations
- **Skill activation**: "I'm using the [skill-name] skill to [purpose]" (standard format, 5 skills)
- **Design presentation**: "Once you believe you understand what you're building, present the design" (brainstorming)
- **One-question-at-a-time**: Each question is its own message (brainstorming)
- **Incremental section approval**: "Ask after each section whether it looks right so far" (brainstorming)
- **Structured options**: Present exactly 4 options (finishing-a-branch)

The brainstorming variations extend the pattern from "announce what skill you're using" to "announce what you're doing at every step." The one-question-at-a-time rule and section-by-section approval both serve the same transparency function at a finer granularity.

## Cross-References

### Relies On Assumptions
- Users need visibility into agent process selection
- Agents will silently skip or change processes without announcement requirements
- Public commitment increases process compliance
- Standardized formats enable pattern detection

### Protected By Interceptions
- Skill flow graph enforces announcement as a mandatory step
- "Announce at start" directives with exact phrasing leave no ambiguity

### Composes With Patterns
- Pipeline with hard gates (announcements occur at pipeline transitions)
- Decomposition into phases (each phase can be announced)
- Read-before-write (announcements signal the transition from reading to action)
- Self-interrogation via red flags (announcements make the chosen process visible for self-checking)

### Instances Across Frameworks
None analyzed yet.
