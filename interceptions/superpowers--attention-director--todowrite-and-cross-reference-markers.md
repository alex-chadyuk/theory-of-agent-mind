# Interception: TodoWrite Integration and Cross-Reference Markers

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: attention-director
- **Target Failure Mode**: Checklist abandonment and skill fragmentation -- LLM loses track of multi-step processes mid-execution, or fails to load prerequisite skills
- **Delivery Mechanism**: prompt-text (structural conventions across multiple skills)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 68-72
- **Quote**:
> "Has checklist?" [shape=diamond];
> "Create TodoWrite todo per item" [shape=box];
> ...
> "Has checklist?" -> "Create TodoWrite todo per item" [label="yes"];
> "Has checklist?" -> "Follow skill exactly" [label="no"];

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 21-22
- **Quote**:
> You MUST create a task for each of these items and complete them in order:

- **File**: skills/writing-skills/SKILL.md
- **Lines**: 280-287
- **Quote**:
> ### 4. Cross-Referencing Other Skills
>
> **When writing documentation that references other skills:**
>
> Use skill name only, with explicit requirement markers:
> - GOOD: `**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
> - GOOD: `**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
> - BAD: `See skills/testing/test-driven-development` (unclear if required)
> - BAD: `@skills/testing/test-driven-development/SKILL.md` (force-loads, burns context)

- **File**: skills/writing-skills/SKILL.md
- **Lines**: 17-19
- **Quote**:
> **REQUIRED BACKGROUND:** You MUST understand superpowers:test-driven-development before using this skill. That skill defines the fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 117-124
- **Quote**:
> **Spec Self-Review:**
> After writing the spec document, look at it with fresh eyes:
>
> 1. **Placeholder scan:** Any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
> 2. **Internal consistency:** Do any sections contradict each other? Does the architecture match the feature descriptions?
> 3. **Scope check:** Is this focused enough for a single implementation plan, or does it need decomposition?
> 4. **Ambiguity check:** Could any requirement be interpreted two different ways? If so, pick one and make it explicit.

## The Interception

### Trigger
Two distinct trigger conditions: (1) When a skill contains a checklist, the skill flow diagram (using-superpowers) requires converting it to TodoWrite tasks. This fires whenever a skill with a checklist is invoked. (2) When a skill references another skill, the REQUIRED SUB-SKILL or REQUIRED BACKGROUND marker forces loading the prerequisite before proceeding.

### Redirect
For checklists: redirects from "mentally track steps" to "create explicit TodoWrite items that persist across the conversation." For cross-references: redirects from "assume familiarity" to "invoke the prerequisite skill before continuing." For spec self-review: redirects from "done writing spec" to a 4-point verification checklist.

### Mechanism
Three distinct mechanisms working together:
1. **TodoWrite integration**: The using-superpowers flow diagram includes a decision node ("Has checklist?") that branches to "Create TodoWrite todo per item." This externalizes the checklist from the LLM's working memory to a persistent tracking tool, preventing items from being dropped during long execution sequences.
2. **Cross-reference markers**: The REQUIRED SUB-SKILL and REQUIRED BACKGROUND conventions create explicit dependency declarations between skills. These are prompt-text conventions, not structural enforcement, but their standardized format makes them easy to recognize and follow.
3. **Spec self-review checklist**: A 4-point inline checklist (placeholder scan, internal consistency, scope check, ambiguity check) that forces the LLM to re-examine its own output with specific evaluation criteria.

## Failure Mode Analysis

### What Goes Wrong Without This
Without TodoWrite integration, the LLM attempts to hold multi-step checklists in its working memory (context window). Over long interactions, items are forgotten, skipped, or completed out of order. Without cross-reference markers, the LLM encounters references to other skills and either ignores them (losing prerequisite knowledge) or force-loads them via @ syntax (wasting context window on content not yet needed). Without spec self-review, the LLM produces specs with placeholder text, internal contradictions, or ambiguous requirements that cause implementation failures.

### How Common Is This Failure
Checklist abandonment is very common in long interactions. The brainstorming skill's 9-step checklist (lines 23-33) would be nearly impossible to complete reliably without externalized tracking. The writing-skills skill explicitly warns against @ links because "@ syntax force-loads files immediately, consuming 200k+ context before you need them" (line 289), indicating this was a real resource-waste problem.

### Model Specificity
Context-window limitations affect all LLMs, but the specific failure modes vary. Claude's extended context windows (200k tokens) make the @ force-loading problem particularly expensive. The TodoWrite integration is specific to Claude Code's tool ecosystem.

## Layering

### Layer Depth
First-order attention directors that complement content-level interceptions. TodoWrite provides process tracking for skills that contain checklists. Cross-reference markers provide dependency management between skills. The spec self-review provides output verification within the brainstorming workflow.

### Related Interceptions
- Brainstorming HARD-GATE (relies on checklist tracking to enforce the 9-step process)
- TDD verification checklist (8-item checklist that benefits from TodoWrite tracking)
- Writing-skills creation checklist (multi-phase checklist with TodoWrite requirement)
- CSO description anti-pattern (related to how skills reference each other)

### Guards Pattern
Guards multi-step process completion and inter-skill dependency management. Without these mechanisms, complex workflows degrade as steps are dropped and prerequisites are skipped.

### Based On Assumption
LLMs have limited working memory for multi-step processes. The framework assumes that any process with more than 3-4 steps will suffer from step-dropping without external tracking. It also assumes that skill dependencies must be explicitly declared because the LLM cannot infer prerequisite knowledge requirements.

## Effectiveness

### Evidence of Effectiveness
The writing-skills skill mandates TodoWrite explicitly: "IMPORTANT: Use TodoWrite to create todos for EACH checklist item below" (line 599). The brainstorming skill requires it: "You MUST create a task for each of these items" (line 21). The consistent use of MUST language indicates this was not optional after observing checklist failures.

### Potential Weaknesses
1. TodoWrite adds overhead -- creating todos for each checklist item takes time and context tokens.
2. The cross-reference markers are conventions, not enforced structures. The LLM may see "REQUIRED BACKGROUND" and skip the prerequisite anyway.
3. The spec self-review checklist depends on the LLM honestly evaluating its own output, which may be subject to confirmation bias.

### Comparable Approaches
Some frameworks use structured output formats for process tracking. The TodoWrite integration is distinctive to Claude Code's tooling. The REQUIRED SUB-SKILL/REQUIRED BACKGROUND convention is unique to superpowers -- most skill systems lack explicit inter-skill dependency declarations.
