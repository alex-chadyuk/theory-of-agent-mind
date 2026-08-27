# Assumption: Agent Platforms Natively Support Slash Command Invocation

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 113-114
- **Quote**:
> Launch your AI assistant in the project directory. Most agents expose spec-kit as `/speckit.*` slash commands; Codex CLI in skills mode uses `$speckit-*` instead.

### Supporting Evidence
- **File**: AGENTS.md, lines 19-24 — "Each agent has its own conventions for: **Command file formats** (Markdown, TOML, etc.), **Directory structures** (`.claude/commands/`, `.windsurf/workflows/`, etc.), **Command invocation patterns** (slash commands, CLI tools, etc.), **Argument passing conventions** (`$ARGUMENTS`, `{{args}}`, etc.)"
- **File**: templates/commands/specify.md, line 60 — "The text the user typed after `/speckit.specify` in the triggering message **is** the feature description."
- **File**: AGENTS.md, lines 389-414 — Extensive listing of directory conventions shows 28+ different directory structures, each implementing agent-specific command/workflow/prompt/skill/rule patterns.
- **File**: templates/commands/specify.md, lines 12-13 — Script metadata with sh/ps variants assumes the platform will resolve {SCRIPT} to the correct path: `scripts: sh: scripts/bash/create-new-feature.sh "{ARGS}"`

## The Assumption

Spec Kit assumes that every supported agent platform provides a mechanism for registering and invoking structured commands via user-typed triggers (slash commands, skills, prompts, or workflows). The framework's entire interaction model is built on the user typing `/speckit.specify <description>` and the platform loading the corresponding command template, injecting the user's arguments into `$ARGUMENTS`, resolving `{SCRIPT}` placeholders to actual file paths, and presenting the template contents to the LLM as instructions. This is a platform-level capability that must exist before any framework functionality works.

## Why This Is an Assumption

Slash command support is a platform feature, not a given. Not all AI agents or LLM interfaces support custom command registration. Even among those that do, the implementations vary significantly — some support markdown-based commands, some TOML, some require specific directory structures, some use frontmatter metadata, and some need special invocation syntax (Codex uses `$speckit-*` instead of `/speckit.*`). The framework handles format differences but cannot create the underlying capability. A user with an agent that lacks custom command support would need to manually paste command template contents into their conversation.

## Implications

This assumption limits the framework's addressable market to agent platforms with command/slash-command infrastructure. It also means the framework must maintain separate directory structures and format adaptations for every supported agent — currently 28+ — creating a significant maintenance burden. The framework's AGENTS.md is essentially a compatibility layer specification documenting how to map the universal command templates to each platform's conventions.

## Dependencies and Conflicts

### Depends On
- Agent platform supports custom command file registration
- Platform correctly resolves {SCRIPT} placeholders to file paths
- Platform injects user arguments into $ARGUMENTS or {{args}} placeholders
- Platform loads command template content as agent instructions

### Conflicts With
- Simple chat interfaces without command infrastructure
- API-only LLM integrations
- Agents that do not support custom command registration

### Related Patterns
- Template-as-universal-interface pattern (one template, many formats)
- Platform-specific format adaptation (Markdown, TOML, frontmatter variants)
- {SCRIPT} and $ARGUMENTS as platform-resolved placeholders

### Related Interceptions
- None. If the platform does not support slash commands, the framework provides no alternative interaction pattern.
