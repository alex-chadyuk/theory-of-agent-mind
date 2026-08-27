# Pattern: Modular System Prompt Pipeline

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/claude-code.md
- **Lines**: 42-44
- **Quote**:
> Claude Code is heavily prescriptive, with a distinctive architecture: the overarching system prompt is assembled from 110+ modular strings, each focused on one behavioral rule or context. Most modules use strong modal language (MUST, NEVER, CRITICAL, STRICTLY PROHIBITED). The framework is not advisory — it does not suggest behaviors, it mandates them.

### Additional Occurrences

**Mode-level overrides** (knowledge-base/frameworks/claude-code.md, lines 231-237):
> Claude Code implements an explicit layered priority system:
> 1. **Hard safety floor** (never overridable): Security monitor block rules, malware analysis restrictions, never-force-push-main, never-skip-hooks
> 2. **Mode-level overrides** (user-activatable): Plan mode, auto mode, minimal mode
> 3. **CLAUDE.md / durable instructions**: User-defined project or user-level instructions
> 4. **Default operational instructions**: assembled conditionally based on environment, tools, current context
> 5. **Tool descriptions / sub-policies**: Tool-specific rules embedded in Bash descriptions, git safety protocols

**System reminder injection** (knowledge-base/frameworks/claude-code.md):
> 37 event-triggered injection prompts (injected as system-role context into the active conversation)

**Plan mode supercedes** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 17):
> Plan mode is active... This supercedes any other instructions you have received.

**Conditional assembly** (knowledge-base/frameworks/claude-code.md):
> The main system prompt is assembled from ~110 fragments based on environment, mode, tools available, platform, and configuration.

## Pattern Description

Claude Code's behavioral architecture is itself a pipeline: a set of 110+ modular prompt fragments assembled conditionally at session startup, combined with 37 event-triggered system reminders that modify the active context throughout the session. The result is a layered, priority-ordered behavioral stack where higher-priority layers override lower-priority ones.

The layers are:
1. **Hard safety floor**: immutable rules (security monitor, malware analysis, git never-rules)
2. **Mode overrides**: plan mode, auto mode, minimal mode — user-activatable, override defaults
3. **CLAUDE.md**: user/project-level durable instructions
4. **Default operational fragments**: ~110 modular strings assembled conditionally
5. **Tool descriptions**: per-tool behavioral rules (git safety, bash preference hierarchy)

During a session, the active behavioral stack can change: plan mode activation inserts a high-priority override that "supercedes any other instructions you have received." Token budget reminders inject resource awareness. Hook outcomes modify the agent's available context. The stack is not static — it evolves as the session progresses.

## Underlying Theory

A monolithic system prompt is brittle: adding a new behavioral rule requires editing and re-testing the entire prompt. Modularizing into 110+ focused fragments enables independent maintenance of each behavioral constraint without affecting others. A prompt that governs commit discipline can be updated without touching the prompt that governs output efficiency.

Conditional assembly (include only fragments relevant to the current context) also reduces prompt token overhead: a session without git operations doesn't need the git safety protocol tokens; a session in minimal mode strips ambient features entirely.

The priority layer structure reflects a theory about instruction conflict: when instructions conflict, which instruction wins? Rather than leaving this to prompt ordering or LLM judgment, Claude Code makes priority explicit and structured. The hard safety floor cannot be overridden regardless of what other instructions say. Plan mode supercedes other instructions explicitly.

## Mechanism

### Structure
Session startup assembly:
1. Hard safety floor always included
2. Mode detection → include relevant mode-specific fragments
3. Tool availability → include relevant tool description fragments
4. Environment detection → include environment-specific fragments
5. CLAUDE.md loaded and injected
6. ~110 default operational fragments assembled conditionally

During session:
- Events trigger system reminders (injected as system-role messages)
- Mode changes inject mode-specific overrides (plan mode supercedes others)
- Hook outcomes inject outcome-specific context
- Resource state injected at thresholds (token usage, USD budget)

Priority resolution:
- Conflicts resolved by priority layer (safety floor > mode > CLAUDE.md > defaults > tools)
- Plan mode explicitly supercedes all other instructions

### Enforcement
- "This supercedes any other instructions you have received" — explicit priority declaration in plan mode
- Hard safety floor framing: "never overridable"
- Minimal mode strips ambient features (CLAUDE.md auto-discovery, hooks, auto-memory) — structural, not advisory
- 110+ modular fragments enables precise behavioral control without monolithic prompt

### Variations
- **Standard mode**: full default operational stack
- **Plan mode**: mode override inserted at high priority
- **Auto mode**: confirmation threshold lowered; safety floor retained
- **Minimal mode**: ambient features stripped; skills still resolve
- **Learning mode**: contribution-request behavior added

## Cross-References

### Relies On Assumptions
- Modular prompt fragments can be independently updated and assembled without semantic conflicts
- The runtime assembly logic can reliably determine which fragments are relevant
- Priority layers resolve conflicts without ambiguity in practice
- Mode-level overrides are a reliable escape hatch for changing the behavioral contract

### Protected By Interceptions
- Hard safety floor cannot be overridden regardless of other instructions
- Plan mode supercedes declaration prevents other instructions from defeating plan mode constraints
- "Questions are not consent" prevents conversational context from implicitly modifying the behavioral stack

### Composes With Patterns
- invisible-scaffolding (system reminders are the dynamic part of the modular prompt pipeline)
- dream-memory-consolidation (memory files are assembled into context alongside the prompt stack)
- review-gates (plan mode is a mode gate that changes the behavioral pipeline)

### Instances Across Frameworks
- No other analyzed framework has a 110+-fragment modular prompt assembly with explicit priority layers
- Other frameworks have multi-section prompts but not programmatic conditional assembly from discrete fragments
- Claude Code's modular pipeline is architecturally unique and is the source of its layered prescriptiveness
