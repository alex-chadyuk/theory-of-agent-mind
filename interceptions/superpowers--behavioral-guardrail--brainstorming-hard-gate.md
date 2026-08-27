# Interception: Brainstorming HARD-GATE Implementation Block

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Implementation without design -- LLM jumps to coding before understanding requirements, skipping design exploration
- **Delivery Mechanism**: prompt-text (skill content loaded on demand, with structural reinforcement via HTML-like tag)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 12-15
- **Quote**:
> <HARD-GATE>
> Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
> </HARD-GATE>

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 17-19
- **Quote**:
> ## Anti-Pattern: "This Is Too Simple To Need A Design"
>
> Every project goes through this process. A todo list, a single-function utility, a config change -- all of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The design can be short (a few sentences for truly simple projects), but you MUST present it and get approval.

- **File**: skills/brainstorming/SKILL.md
- **Lines**: 66-67
- **Quote**:
> **The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

## The Interception

### Trigger
Any attempt to invoke an implementation skill, write code, scaffold a project, or take any implementation action before a design has been presented to and approved by the user. The trigger is unconditional -- it applies to "EVERY project regardless of perceived simplicity."

### Redirect
Redirects to the brainstorming checklist: (1) explore project context, (2) offer visual companion if applicable, (3) ask clarifying questions one at a time, (4) propose 2-3 approaches, (5) present design, (6) get user approval, (7) write design doc, (8) spec self-review, (9) user reviews spec. Only after all 9 steps does the gate open, and it opens only to writing-plans (not to any implementation skill).

### Mechanism
Uses an HTML-like `<HARD-GATE>` tag, which serves as a structural signal distinct from regular prose. The tag name communicates the non-negotiable nature of the constraint. The "Anti-Pattern" section (lines 17-19) preemptively addresses the most common evasion: claiming the project is too simple for design. The terminal-state constraint (line 66) prevents the LLM from jumping from design to implementation by channeling all post-brainstorming flow through writing-plans.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs default to immediate implementation when given a task description. "Build X" triggers code generation, not design exploration. This produces implementations based on unexamined assumptions, missing requirements the user didn't explicitly state, and designs that don't account for existing codebase patterns. The resulting rework is more expensive than the design phase would have been.

### How Common Is This Failure
Very common. The "Too Simple To Need A Design" anti-pattern section suggests this is the primary evasion path. The emphasis that "Simple projects are where unexamined assumptions cause the most wasted work" is a counter-intuitive insight that addresses the LLM's tendency to scale process to perceived complexity.

### Model Specificity
Applies to all code-generating LLMs. Claude models in particular tend to be eager to demonstrate capability by producing code quickly, making the implementation-before-design failure mode especially common.

## Layering

### Layer Depth
First-order behavioral guardrail with structural reinforcement. The `<HARD-GATE>` tag is a structural mechanism that supplements the prose instruction. The "too simple" anti-pattern section is a first-order defense against the most common evasion.

### Related Interceptions
- Skill priority ordering (process skills first, implementation skills second -- using-superpowers lines 97-102)
- Spec self-review checklist (placeholder scan, internal consistency, scope check, ambiguity check -- brainstorming lines 118-124)
- User Review Gate (lines 126-131 -- requires explicit user approval before proceeding)

### Guards Pattern
Guards the brainstorming-then-planning workflow. Without this, the entire design phase collapses and the framework degrades to "LLM writes code directly."

### Based On Assumption
Implementation without design is the dominant failure mode in agentic coding. The framework assumes that the default LLM behavior of immediate code generation almost always produces suboptimal results compared to a design-first approach, even for "simple" projects.

## Effectiveness

### Evidence of Effectiveness
The 9-step checklist with explicit user approval gates at steps 5 and 8 provides structural verification that the gate is not bypassed. The terminal-state constraint (only writing-plans, not implementation skills) prevents a subtle evasion where the LLM "brainstorms" briefly then jumps to implementation.

### Potential Weaknesses
1. The gate depends on the brainstorming skill being invoked in the first place. If the using-superpowers skill-invocation mechanism fails, this gate never activates.
2. The user can approve a minimal design, effectively bypassing the gate's intent without the LLM violating any rules.
3. No structural enforcement prevents the LLM from generating code inside a "design presentation" -- it could present code as a "design."

### Comparable Approaches
Some frameworks include "plan before coding" instructions, but the `<HARD-GATE>` structural tag, the "too simple" anti-pattern, and the terminal-state constraint limiting post-brainstorming flow are distinctive to superpowers.
