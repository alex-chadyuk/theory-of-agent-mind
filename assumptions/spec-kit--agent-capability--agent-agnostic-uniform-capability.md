# Assumption: All AI Agents Possess Uniform Command-Template Execution Capability

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: AGENTS.md
- **Lines**: 28-55
- **Quote**:
> | Agent                      | Directory              | Format   | CLI Tool        | Description                 |
> | **Claude Code**            | `.claude/commands/`    | Markdown | `claude`        | Anthropic's Claude Code CLI |
> | **Gemini CLI**             | `.gemini/commands/`    | TOML     | `gemini`        | Google's Gemini CLI         |
> | **GitHub Copilot**         | `.github/agents/`      | Markdown | N/A (IDE-based) | GitHub Copilot in VS Code   |
> [... 25+ more agents listed with identical command support ...]

### Supporting Evidence
- **File**: templates/commands/specify.md, line 1-14 — The same command template is deployed identically to all 28+ agents, with only format adaptation (Markdown vs TOML) and placeholder differences ($ARGUMENTS vs {{args}}).
- **File**: AGENTS.md, lines 354-355 — "**Standard format:** Command content with {SCRIPT} and $ARGUMENTS placeholders" — a single template generates commands for all agents.
- **File**: spec-driven.md, lines 165-167 — "The true power of these commands lies not just in automation, but in how the templates guide LLM behavior toward higher-quality specifications" — no differentiation by agent capability.
- **File**: AGENTS.md, lines 7-9 — "The toolkit supports multiple AI coding assistants, allowing teams to use their preferred tools while maintaining consistent project structure and development practices."

## The Assumption

Spec Kit assumes that all 28+ supported AI agents possess equivalent capability to execute the same structured command templates. Every command (specify, plan, tasks, implement, clarify, analyze, checklist, constitution) is deployed as an identical template across all agents, differentiated only by file format (Markdown vs TOML) and argument placeholder syntax. There is no model-tiering, no capability-gated command variants, no simplified command paths for less capable agents, and no warning that certain agents may perform better than others at complex multi-step workflows.

## Why This Is an Assumption

AI agents vary dramatically in capability. Claude Code, Gemini CLI, and GitHub Copilot operate on fundamentally different underlying models with different context windows, instruction-following fidelity, tool-use patterns, and reasoning depth. The specify command requires multi-step reasoning (parse description, generate branch name, run shell script, parse JSON, fill template, run validation, handle clarifications), which demands capabilities that not all agents may reliably provide. A framework making a different assumption would tier commands by agent capability, provide simplified fallback paths, or explicitly recommend certain agents for complex tasks.

## Implications

This assumption means Spec Kit's user experience quality is entirely dependent on the weakest link in any given agent's capability chain. If a user chooses a less capable agent, they may get poorly filled templates, missed quality gates, or failed script executions with no framework-level guidance on recovery. The framework delegates the entire "does this agent work well enough?" question to the user's implicit knowledge. It also means the framework cannot optimize for any specific agent's strengths.

## Dependencies and Conflicts

### Depends On
- All supported agents can parse multi-step markdown instructions
- All supported agents can execute shell commands and parse JSON output
- All supported agents can fill templates while respecting structural constraints
- All supported agents can manage git operations (branch creation, checkout)

### Conflicts With
- superpowers' model-tiering assumption (which assigns different model tiers to different task complexity levels)
- get-shit-done's model-tiering assumption (which uses cheap models for mechanical tasks, capable models for complex ones)
- Reality of agent capability variance across 28+ different AI tools

### Related Patterns
- Template-as-universal-interface pattern (one template, many agents)
- Agent-agnostic design principle

### Related Interceptions
- None. The framework has no interception to detect or compensate for agent capability differences.

### Theory Linkage
- Relates to the "uniform capability hypothesis" — the belief that instruction-following templates are a sufficient abstraction layer that normalizes agent differences. This is testable: do all 28 agents produce equivalent spec quality from the same template?
