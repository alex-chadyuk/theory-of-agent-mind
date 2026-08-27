# Pattern: Config-Driven Context Injection

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 49-58
- **Quote**:
> ## On Activation
>
> 1. Load config from `{project-root}/_bmad/bmm/config.yaml` and resolve:
>    - Use `{user_name}` for greeting
>    - Use `{communication_language}` for all communications
>    - Use `{document_output_language}` for output documents
>    - Use `{planning_artifacts}` for output location and artifact scanning
>    - Use `{project_knowledge}` for additional context scanning
>
> 2. **Continue with steps below:**
>    - **Load project context** -- Search for `**/project-context.md`. If found, load as foundational reference

### Additional Occurrences

This exact activation pattern appears in ALL agent SKILL.md files:
- bmad-agent-dev, bmad-agent-sm, bmad-agent-qa, bmad-agent-pm, bmad-agent-architect, bmad-agent-ux-designer, bmad-agent-analyst, bmad-agent-tech-writer, bmad-agent-quick-flow-solo-dev

**Workflow config loading** (appears in every workflow.md file, e.g., src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 20-27):
> ### Configuration Loading
> Load config from `{project-root}/_bmad/bmm/config.yaml` and resolve:
> - `project_name`, `user_name`
> - `communication_language`, `document_output_language`
> - `user_skill_level`
> - `implementation_artifacts`
> - `date` as system-generated current datetime

**Project context as constitution** (docs/reference/workflow-map.md, lines 81):
> Create `project-context.md` to ensure AI agents follow your project's rules and preferences. This file works like a constitution for your project.

**Communication language enforcement** (appears in multiple workflow.md files):
> YOU MUST ALWAYS SPEAK OUTPUT in your Agent communication style with the config `{communication_language}`

## Pattern Description

BMAD uses a centralized configuration system (config.yaml) that is loaded at the start of every agent activation and every workflow execution. This config contains:

- **User identity**: `user_name` for personalized greetings
- **Language**: `communication_language` and `document_output_language` for multilingual support
- **Skill level**: `user_skill_level` affects communication complexity (but not code quality)
- **Path resolution**: `planning_artifacts`, `implementation_artifacts`, `project_knowledge` directories
- **Project identity**: `project_name` for branding in outputs

The project-context.md file provides a second layer of context injection -- a cross-cutting "constitution" that encodes project-specific rules, technology stack decisions, and implementation conventions. Every agent that loads project context inherits the same project-level constraints.

This two-layer injection (config.yaml for framework configuration + project-context.md for project conventions) ensures that all agents, regardless of their persona or phase, operate with consistent environmental parameters.

## Underlying Theory

LLM agents spawned independently have no shared state. Without a centralized configuration, each agent must be separately configured, leading to inconsistencies. The config.yaml file serves as the shared environment that all agents inherit, analogous to environment variables in a microservices architecture.

The project-context.md file addresses a different problem: project-specific conventions that are "unobvious details that LLMs need to be reminded of." These are patterns that a human developer would know from team experience but that an LLM cannot infer from code alone.

## Mechanism

### Structure
- `{project-root}/_bmad/bmm/config.yaml`: Framework configuration (user, language, paths)
- `{project-root}/_bmad/core/config.yaml`: Core skills configuration (used by party mode, brainstorming)
- `**/project-context.md`: Project conventions and rules (optional, loaded if exists)
- `{project-root}/_bmad/_config/agent-manifest.csv`: Agent roster for party mode

### Enforcement
- Every agent's On Activation begins with config loading (universal pattern)
- Every workflow's initialization begins with config loading
- "YOU MUST ALWAYS SPEAK OUTPUT in your Agent communication style with the config `{communication_language}`" -- mandatory communication language enforcement
- "User skill level affects conversation style ONLY, not code updates" -- prevents skill level from degrading output quality
- Project context searched via glob pattern (`**/project-context.md`) for flexible location

### Variations
- **BMM config**: Full config for main method workflows (user, language, paths, skill level)
- **Core config**: Lighter config for standalone skills (user, language)
- **Project context**: Optional but recommended; generated via dedicated workflow or manually created
- **Agent manifest**: CSV-based roster for party mode agent discovery

## Cross-References

### Relies On Assumptions
- Independently spawned agents need shared configuration for consistency
- Project conventions are not inferable from code alone
- Communication language and skill level must be centrally managed
- Path resolution must be consistent across all agents and workflows

### Protected By Interceptions
- Universal activation sequence makes config loading unavoidable
- "YOU MUST ALWAYS" language for communication language enforcement
- Glob pattern search for project-context.md ensures discovery regardless of exact location
- Skill level isolation ("conversation style ONLY") prevents quality degradation

### Composes With Patterns
- Read-before-write (config loading is the first read action)
- Persona-based role specialization (config provides context for persona expression)
- Artifact cascade (config resolves paths for artifact discovery)
- Four-phase lifecycle pipeline (config paths organize outputs by phase)

### Instances Across Frameworks
- **Superpowers**: Uses CLAUDE.md and skill files for configuration but without centralized YAML config
- **Get-Shit-Done**: Uses plan files and convention files but without a universal activation sequence
- BMAD's centralized config.yaml with universal activation sequence and project-context.md constitution is unique in providing both framework-level and project-level context injection through standardized mechanisms
