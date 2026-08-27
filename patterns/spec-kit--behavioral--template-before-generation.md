# Pattern: Template-Before-Generation

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 95
- **Quote**:
> 3. Load `templates/spec-template.md` to understand required sections.

### Additional Occurrences
- **templates/commands/plan.md, line 65**: `Load context: Read FEATURE_SPEC and /memory/constitution.md. Load IMPL_PLAN template (already copied).`
- **templates/commands/tasks.md, line 79**: `Generate tasks.md: Use templates/tasks-template.md as structure`
- **templates/commands/checklist.md, line 210**: `Generate the checklist following the canonical template in templates/checklist-template.md for title, meta section, category headings, and ID formatting.`
- **templates/commands/constitution.md, line 19**: `This file is a TEMPLATE containing placeholder tokens in square brackets (e.g. [PROJECT_NAME], [PRINCIPLE_1_NAME]). Your job is to (a) collect/derive concrete values, (b) fill the template precisely`
- **spec-driven.md, lines 166-167**: `The true power of these commands lies not just in automation, but in how the templates guide LLM behavior toward higher-quality specifications.`

## Pattern Description

Every Spec Kit command follows the same behavioral pattern: before generating any output, the agent must load and read the relevant template. The template defines required sections, heading hierarchy, placeholder structure, and quality constraints. The agent then fills the template rather than generating content from scratch.

This is a structural read-before-write pattern -- the template is not optional context but a mandatory structural scaffold that constrains generation. The specify command loads `spec-template.md`, the plan command loads `plan-template.md`, the tasks command loads `tasks-template.md`, the checklist command loads `checklist-template.md`, and the constitution command operates on a pre-existing template with placeholder tokens.

## Underlying Theory

Unconstrained LLM generation produces inconsistent output structures. Two runs of "create a specification" might produce entirely different section orderings, heading levels, and content organization. Templates solve this by providing a fixed skeleton that the agent fills in. The framework's SDD philosophy document makes this explicit: "templates guide LLM behavior toward higher-quality specifications" by acting as "sophisticated prompts that constrain the LLM's output in productive ways."

Without templates, each generated artifact would be a one-off creation with no guaranteed structure, making cross-artifact analysis (the analyze command) and downstream consumption (plan reading spec, tasks reading plan) unreliable.

## Mechanism

### Structure
1. Command is invoked by user
2. Script runs to discover context (paths, prerequisites)
3. Agent loads the relevant template file
4. Agent reads the template to understand: required sections, optional sections, placeholder format, quality constraints
5. Agent generates content by filling template structure, not by creating new structure
6. For templates with placeholder tokens (constitution): agent replaces tokens with concrete values
7. For templates with section structure (spec, plan, tasks): agent writes content into each section

### Enforcement
- Template loading is a numbered step in every command's execution flow
- The plan command's setup script physically copies the template to the feature directory before the agent writes to it
- The tasks template includes explicit warnings: "DO NOT keep these sample tasks in the generated tasks.md file"

### Variations
- **Token replacement**: Constitution template uses `[PLACEHOLDER]` tokens replaced with concrete values
- **Section filling**: Spec/plan/tasks templates provide section headings and guidance; agent fills content
- **Structure reference**: Checklist template provides format guidance that the agent follows when generating new content

## Cross-References

### Relies On Assumptions
- That template structures are comprehensive enough to cover all necessary content
- That LLMs can reliably fill templates without losing the structural constraints

### Protected By Interceptions
- Quality validation checklists verify that all mandatory sections are completed
- analyze.md checks cross-artifact consistency, which is only possible because templates ensure predictable structure

### Composes With Patterns
- spec-kit--organizational--artifact-cascade (templates define the structure of each cascade artifact)
- spec-kit--behavioral--prerequisite-script-execution (scripts prepare the context before template loading)
- spec-kit--organizational--template-resolution-layering (templates can be overridden via presets and extensions)

### Instances Across Frameworks
- Superpowers uses read-before-write for code files but not for specification generation
- Get-Shit-Done has no template system; it relies on prompt instructions alone

### Theory Linkage
Implements structural scaffolding -- providing a pre-built framework that constrains and guides generation. Related to instructional scaffolding in education, where a learner is given a structure that supports performance while building competence.

## Economic Attributes
- **Cost Tier**: low -- templates are small files that cost minimal tokens to load
- **When to Skip**: Never; templates are mandatory for every command
- **Tradeoff**: Rigidity -- templates may not fit every possible feature structure, but the consistency benefit outweighs the flexibility cost
