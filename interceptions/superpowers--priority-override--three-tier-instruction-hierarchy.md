# Interception: Three-Tier Instruction Priority Hierarchy

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: priority-override
- **Target Failure Mode**: Instruction conflict resolution -- LLM faces contradictory instructions from user, skills, and system prompt with no clear precedence
- **Delivery Mechanism**: prompt-text (injected via session-start hook in EXTREMELY_IMPORTANT wrapper) + structural-constraint (SUBAGENT-STOP tag)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 19-26
- **Quote**:
> ## Instruction Priority
>
> Superpowers skills override default system prompt behavior, but **user instructions always take precedence**:
>
> 1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) -- highest priority
> 2. **Superpowers skills** -- override default system behavior where they conflict
> 3. **Default system prompt** -- lowest priority
>
> If CLAUDE.md, GEMINI.md, or AGENTS.md says "don't use TDD" and a skill says "always use TDD," follow the user's instructions. The user is in control.

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 97-102
- **Quote**:
> ## Skill Priority
>
> When multiple skills could apply, use this order:
>
> 1. **Process skills first** (brainstorming, debugging) - these determine HOW to approach the task
> 2. **Implementation skills second** (frontend-design, mcp-builder) - these guide execution

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 6-8
- **Quote**:
> <SUBAGENT-STOP>
> If you were dispatched as a subagent to execute a specific task, skip this skill.
> </SUBAGENT-STOP>

- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 247-248
- **Quote**:
> - **Start code quality review before spec compliance is ✅** (wrong order)

## The Interception

### Trigger
Any situation where the LLM faces conflicting instructions from different sources. Three specific conflict scenarios are addressed: (1) user instructions vs. skill instructions, (2) multiple applicable skills, and (3) subagent context vs. controller context. Additionally, within the SDD workflow, spec compliance review must precede code quality review.

### Redirect
The hierarchy resolves conflicts deterministically: user > skills > system prompt. Within skills, process skills precede implementation skills. Within the SDD review pipeline, spec compliance precedes code quality. For subagents, the `<SUBAGENT-STOP>` tag prevents the using-superpowers skill from activating, preventing subagents from entering the skill-invocation loop.

### Mechanism
Four distinct mechanisms:
1. **Explicit priority list** (lines 22-24): Numbered hierarchy with concrete example of conflict resolution.
2. **Skill ordering rule** (lines 99-102): Process-before-implementation with examples.
3. **SUBAGENT-STOP tag** (lines 6-8): Structural marker that prevents subagents from invoking the skill system, preserving the controller's exclusive role in skill orchestration.
4. **Review ordering** (SDD line 248): Spec compliance before code quality within the review pipeline.

## Failure Mode Analysis

### What Goes Wrong Without This
Without explicit priority resolution: (1) The LLM may follow skill instructions that conflict with user preferences, breaking user trust. (2) The LLM may invoke implementation skills before process skills, producing code before understanding the approach. (3) Subagents may invoke the skill system, consuming context and creating recursive skill-invocation loops. (4) Code quality reviews may evaluate code that doesn't meet spec requirements, wasting effort.

### How Common Is This Failure
Instruction conflicts are inherent to any system with multiple instruction sources. The concrete TDD example ("If CLAUDE.md says 'don't use TDD'...") suggests this conflict was observed in practice. The SUBAGENT-STOP tag addresses a structural problem that would occur every time a subagent is dispatched.

### Model Specificity
Instruction-priority sensitivity varies by model. Claude models tend to weight system-prompt instructions highly, making the user > skills > system prompt hierarchy particularly important for ensuring user control is maintained despite the framework's skill injection mechanism.

## Layering

### Layer Depth
Meta-interception that governs all other interceptions. The priority hierarchy determines which interception takes precedence when they conflict. The SUBAGENT-STOP tag is a structural interception that prevents a specific class of interception (the skill system) from activating in the wrong context.

### Related Interceptions
- Session-start hook (injects the priority hierarchy into every session)
- All skill-level interceptions (subordinate to user instructions per the hierarchy)
- SDD Never list (enforces review ordering)

### Guards Pattern
Guards user agency and control over the framework. Without the user > skills priority, the framework could override user preferences with its own process rules.

### Based On Assumption
Instruction conflicts are inevitable in multi-source systems. The framework assumes that users should always have final authority, that process understanding should precede implementation, and that subagents should not participate in the skill orchestration layer.

## Effectiveness

### Evidence of Effectiveness
The concrete example (TDD vs. user preference, line 26) makes the priority hierarchy actionable rather than abstract. The SUBAGENT-STOP tag provides structural enforcement rather than relying on LLM compliance. The review-ordering constraint is embedded in the SDD workflow's Never list with visual emphasis (bold text).

### Potential Weaknesses
1. The user > skills priority creates a potential escape hatch where users can disable critical safety mechanisms (e.g., TDD, verification).
2. The "process before implementation" ordering depends on the LLM correctly classifying skills as process vs. implementation.
3. The SUBAGENT-STOP tag depends on the subagent's LLM recognizing and obeying the tag -- there is no structural enforcement beyond the prompt.

### Comparable Approaches
Most agentic frameworks have implicit instruction hierarchies but rarely make them explicit. The SUBAGENT-STOP mechanism for preventing recursive skill activation is unique to superpowers.
