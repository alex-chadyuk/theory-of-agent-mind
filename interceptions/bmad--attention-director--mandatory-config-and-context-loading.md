# Interception: Mandatory Config and Project Context Loading at Activation

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: attention-director
- **Target Failure Mode**: LLM operating without project-specific context, producing generic output
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 49-58
- **Quote**:
> 1. Load config from `{project-root}/_bmad/bmm/config.yaml` and resolve:
>    - Use `{user_name}` for greeting
>    - Use `{communication_language}` for all communications
>    - Use `{document_output_language}` for output documents
>    - Use `{planning_artifacts}` for output location and artifact scanning
>    - Use `{project_knowledge}` for additional context scanning
> 2. **Continue with steps below:**
>    - **Load project context** -- Search for `**/project-context.md`. If found, load as foundational reference for project standards and conventions.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 63-69
- **Quote**:
> Load and read full config from `{main_config}` and resolve:
> - `project_name`, `planning_artifacts`, `implementation_artifacts`, `user_name`
> - `communication_language`, `document_output_language`, `user_skill_level`
> - `date` as system-generated current datetime
> - `project_context` = `**/project-context.md` (load if exists)
> - CLAUDE.md / memory files (load if exist)

This activation pattern appears in every agent SKILL.md and every workflow.md file.

## The Interception

### Trigger
Every agent activation and workflow initialization, before any user-facing action occurs.

### Redirect
The LLM's attention is directed to project-specific configuration and context files before it can generate any output. This ensures the LLM operates with project-specific knowledge rather than generic defaults.

### Mechanism
A mandatory initialization sequence that loads: (1) config.yaml with project variables, (2) project-context.md for coding standards and patterns, (3) optionally CLAUDE.md/memory files for persistent context. The glob pattern `**/project-context.md` ensures the file is found regardless of project structure. The framework resolves config variables that are used throughout the workflow, binding the LLM's behavior to project-specific settings.

## Failure Mode Analysis

### What Goes Wrong Without This
Without forced context loading, the LLM generates output based on generic training data rather than project-specific conventions. This produces: code that violates project standards, communications in the wrong language, output files in wrong locations, and implementations that ignore established patterns.

### How Common Is This Failure
Would be very frequent without this interception. LLMs default to generic patterns unless project context is explicitly loaded.

### Model Specificity
All LLMs. No model has inherent knowledge of a specific project's conventions.

## Layering

### Layer Depth
First-order interception. This is the foundational attention-directing mechanism that enables all project-specific behavior.

### Related Interceptions
- CSV catalog as attention mechanism (bmad-help) provides workflow-level navigation
- Step-file JIT loading provides step-level attention direction
- Communication language enforcement uses the config loaded here

### Guards Pattern
Guards the context grounding pattern -- ensuring all LLM behavior is grounded in project-specific configuration.

### Based On Assumption
LLMs will not seek out project context on their own. Without mandatory loading, the LLM has no way to discover project conventions, output locations, or communication preferences.

## Effectiveness

### Evidence of Effectiveness
The universal application across all agents and workflows suggests this is considered essential infrastructure rather than optional enhancement. The progressive enrichment (config -> project-context -> CLAUDE.md) shows layered context loading.

### Potential Weaknesses
Context loading consumes context window space. Large project-context.md files may leave insufficient room for actual work. The glob pattern `**/project-context.md` could match multiple files, creating ambiguity.

### Comparable Approaches
Get-Shit-Done uses mandatory files-to-read at initialization. Superpowers uses session-start "EXTREMELY IMPORTANT" injection. All three frameworks recognize that forced context loading at activation is essential, though they implement it differently.
