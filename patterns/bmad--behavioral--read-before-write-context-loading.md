# Pattern: Read-Before-Write Context Loading

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 27-28
- **Quote**:
> - READ the entire story file BEFORE any implementation -- tasks/subtasks sequence is your authoritative implementation guide
> - Execute tasks/subtasks IN ORDER as written in story file -- no skipping, no reordering

### Additional Occurrences

**All agent activation sequences** follow the same pattern (e.g., src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, lines 49-58):
> ## On Activation
> 1. Load config from `{project-root}/_bmad/bmm/config.yaml` and resolve:
>    - Use `{user_name}` for greeting
>    - Use `{communication_language}` for all communications
> [...]
> 2. **Continue with steps below:**
>    - **Load project context** -- Search for `**/project-context.md`. If found, load as foundational reference

This pattern appears identically in: bmad-agent-sm, bmad-agent-dev, bmad-agent-qa, bmad-agent-pm, bmad-agent-architect, bmad-agent-quick-flow-solo-dev, and all other agent SKILL.md files.

**Step-file READ COMPLETELY rule** (appears in 7+ workflow.md files):
> 1. **READ COMPLETELY**: Always read the entire step file before taking any action

**Dev-story step 2** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 175-186):
> <step n="2" goal="Load project context and story information">
>     <critical>Load all available context to inform implementation</critical>
>     <action>Load {project_context} for coding standards and project-wide patterns (if exists)</action>
>     <action>Parse sections: Story, Acceptance Criteria, Tasks/Subtasks, Dev Notes [...]</action>

**Create-story exhaustive analysis** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 9-11):
> - EXHAUSTIVE ANALYSIS REQUIRED: You must thoroughly analyze ALL artifacts to extract critical context - do NOT be lazy or skim!
> - UTILIZE SUBPROCESSES AND SUBAGENTS: Use research subagents, subprocesses or parallel processing if available to thoroughly analyze different artifacts simultaneously

**Code review gather context** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 8):
> - Do not modify any files. This step is read-only.

## Pattern Description

BMAD mandates information loading before any action across every agent and workflow. This manifests in three layers:

1. **Agent activation**: Every agent's On Activation sequence begins with config loading and project context discovery before greeting the user or presenting capabilities. This is universal -- all 12+ agents share this same activation pattern.

2. **Step-file reading**: Every workflow's step processing rules begin with "READ COMPLETELY: Always read the entire step file before taking any action." The agent must understand the full step before executing any part of it.

3. **Implementation context**: The dev-story workflow has a dedicated step (Step 2) solely for loading project context, parsing story sections, and extracting developer guidance. The create-story workflow goes further with "EXHAUSTIVE ANALYSIS REQUIRED" and explicit anti-laziness language.

## Underlying Theory

LLMs have a strong generation bias -- they want to produce output immediately rather than gathering information first. In the context of code implementation, this leads to solutions that ignore project conventions, miss existing patterns, and violate architectural decisions. BMAD addresses this by making context loading a structurally enforced precondition.

The anti-laziness language in create-story ("do NOT be lazy or skim!") suggests the framework designers observed that agents skip over context even when instructed to load it, requiring increasingly emphatic language.

## Mechanism

### Structure
1. Agent activation: config load -> project context discovery -> capability presentation
2. Workflow entry: initialization -> config resolution -> path setup -> first step
3. Step execution: READ COMPLETELY -> follow sequence -> checkpoint
4. Implementation: load story -> load project context -> parse sections -> begin coding

### Enforcement
- Universal activation sequence across all agents (identical pattern repeated 12+ times)
- "READ COMPLETELY" as step processing rule #1 in every workflow
- "EXHAUSTIVE ANALYSIS REQUIRED" with anti-laziness language for context-heavy steps
- Dedicated read-only steps (code review step 1: "Do not modify any files")
- Config loading always precedes any user-facing action

### Variations
- **Agent activation**: Config + project-context loading (uniform across all agents)
- **Step-file reading**: Full step comprehension before any action (structural)
- **Dev-story**: Dedicated context loading step with section parsing
- **Create-story**: Exhaustive multi-artifact analysis with subagent parallelism
- **Code review**: Read-only step 1 that gathers context before any review activity

## Cross-References

### Relies On Assumptions
- LLMs default to generation rather than information gathering
- Agents skip context loading even when instructed, requiring emphatic language
- Project context (conventions, patterns, architecture) must be actively loaded, not assumed
- Config-based personalization requires loading before any user interaction

### Protected By Interceptions
- Universal activation sequence makes context loading a startup ritual
- "Do NOT be lazy or skim!" directly addresses observed agent laziness
- "Do not modify any files" in read-only steps prevents premature action
- Step-file architecture physically separates reading from acting

### Composes With Patterns
- Step-file sequential reasoning (reading is always step 1)
- Context window pressure management (loaded context fills the budget)
- JIT loading (read only what is needed for the current step)

### Instances Across Frameworks
- **Superpowers**: read-before-write is a direct equivalent pattern; both frameworks treat reading as a mandatory precondition for action
- **Get-Shit-Done**: mandatory-initial-read requires loading the plan before execution
- All three frameworks independently converge on this pattern, suggesting it addresses a fundamental LLM limitation
