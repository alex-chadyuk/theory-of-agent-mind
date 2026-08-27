# Assumption: Specialized Sub-Agents (blind-validator, Explore, research-squadron) Exist in the Host Environment

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/CLAUDE.md.template
- **Lines**: 180-248, 360-368
- **Quote**:
> #### 1. Blind-Validator Agent
> **Purpose:** Validate implementation against PRD without seeing code
> ...
> ```bash
> # After implementation:
> /blind-validator .taskmaster/docs/prd.md
> ```
> ...
> #### 4. Research Squadron (Parallel Agents)
> **How to use:**
> ```bash
> /agents:research-squadron "authentication patterns"
> ```

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 148-159 — "Only mark complete when: ... Blind-validator agent confirms compliance with PRD" — the host project's TDD workflow is gated on a third-party agent that this repo does not provide.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 250-256 — "**Best Practices**: Use agents proactively ... Trust agent output - agents are specialized, their results are reliable" — instructs the human/host to TRUST sub-agent outputs.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 217-219 — "**Thoroughness levels**: `quick` / `medium` / `very thorough`" — references a level-of-effort system for the Explore agent that is not implemented here.

## The Assumption

PRD-Taskmaster assumes the host environment already provides three named, specialized sub-agents — `blind-validator`, `Explore`, `general-purpose` — plus the slash command `/agents:research-squadron`. The framework's quality-assurance model HARD-DEPENDS on `blind-validator`: tasks may not be marked complete until it passes. None of these agents are bundled with the repo; they are assumed to exist in the user's Claude Code installation, perhaps from a separate framework (e.g. superpowers, anombyte's other skills).

## Why This Is an Assumption

This is a strong cross-framework dependency. A user installing PRD-Taskmaster fresh will have a CLAUDE.md generated into their project that references `/blind-validator` — a command that may not exist on their system. The framework does not detect this; the validation gate is paper-tigery. A framework not making this assumption would either bundle its own validator, generate task-completion gates from automated tests only, or feature-detect the agent's presence and degrade gracefully.

## Implications

- The TDD/blind-validator workflow described in `CLAUDE.md` may silently break if those agents are not installed — the host agent will hit `/blind-validator` and fail.
- The framework's "validate against PRD without seeing code" pattern is theoretical here; the actual implementation lives elsewhere.
- The framework piggybacks on a broader Claude Code "ecosystem" assumption — it expects the user to be running a richly-equipped CC install, not a vanilla one.
- The recommendation "Trust agent output - agents are specialized, their results are reliable" is itself an assumption about LLM behavior that gets injected into the host project.

## Dependencies and Conflicts

### Depends On
- The host environment provides `/blind-validator`, `/agents:research-squadron`, and Task-tool agent types `Explore` / `general-purpose`.
- Agent invocation costs are bounded enough that "use agents proactively" is sensible advice.
- The user does not have a different `blind-validator` definition that conflicts.

### Conflicts With
- Codex environments (which lack Claude Code's slash commands).
- Bare Claude Code installs without external agent skills.
- Frameworks that bundle their own validators rather than borrow them.

### Related Patterns
- "Use agents to reduce main context consumption" (CLAUDE.md.template:168) — a context-hygiene pattern that depends on agents existing.
- Blind-validation as quality gate (separation of writer and reviewer LLM calls).

### Related Interceptions
- "Only mark task complete after blind-validator passes" (CLAUDE.md.template:370) — a behavioral guardrail that hinges on the assumed agent.

### Theory Linkage
- **quality-theory** (process-correct): completion is gated on running a specific named process (the validator), not on functional outcome alone.
- **autonomy-theory** (graduated-autonomy): the framework assumes a separate "blind reviewer" is doing oversight that the main agent cannot self-perform reliably.
