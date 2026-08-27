# Interception: Template Resolution Precedence

## Metadata
- **Framework**: Spec Kit
- **Type**: priority-override
- **Target Failure Mode**: Ambiguous template selection when multiple template sources provide the same artifact
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: presets/README.md
- **Lines**: 7-13
- **Quote**:
> When Spec Kit needs a template (e.g. `spec-template`), it walks a resolution stack:
>
> 1. `.specify/templates/overrides/` — project-local one-off overrides
> 2. `.specify/presets/<preset-id>/templates/` — installed presets (sorted by priority)
> 3. `.specify/extensions/<ext-id>/templates/` — extension-provided templates
> 4. `.specify/templates/` — core templates shipped with Spec Kit

- **File**: presets/README.md
- **Lines**: 64
- **Quote**:
> Presets **override**, they don't merge. If two presets both provide `spec-template`, the one with the lowest priority number wins entirely.

## The Interception

### Trigger
Activates at runtime whenever any command needs to load a template (spec-template, plan-template, tasks-template, checklist-template, constitution-template). The trigger is the template lookup operation, which must resolve a template name to a single file path.

### Redirect
Ambiguity in template selection is resolved by a four-tier precedence stack: project-local overrides > presets (priority-sorted) > extensions > core templates. This deterministic resolution means the agent never needs to choose between competing templates — the stack resolves the conflict automatically.

### Mechanism
Structural constraint implemented at the CLI/framework level, not as prompt text to the LLM. The resolution stack is walked at runtime by the `specify` CLI tool. Templates override entirely (no merging), eliminating partial-override ambiguity. Within the preset tier, a numeric priority system (lower number = higher precedence) provides additional ordering.

## Failure Mode Analysis

### What Goes Wrong Without This
When multiple template sources exist (core + preset + extension), the agent faces an ambiguous choice. It might use the core template when a project-specific override exists, or merge templates in unpredictable ways, or alternate between templates across different command invocations. This inconsistency breaks the specification pipeline because artifacts generated from different templates have incompatible structures.

### How Common Is This Failure
Uncommon in projects using only core templates, but increasingly likely as the ecosystem grows with community presets and extensions. The framework's explicit "override, don't merge" rule (line 64) suggests that merging was considered and rejected as a potential source of confusion.

### Model Specificity
Not model-specific — this is a structural constraint at the CLI level that applies regardless of which AI agent executes the commands. The LLM does not need to understand the resolution stack; it simply loads the template the CLI resolves.

## Layering

### Layer Depth
First-order structural constraint. The resolution happens at the tooling level, making it more robust than prompt-text interceptions because the LLM cannot accidentally override it.

### Related Interceptions
- Constitution supremacy (parallel precedence hierarchy for governance)
- User input primacy (prompt-level precedence for user instructions)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`

### Based On Assumption
- `spec-kit--llm-behavior--template-structure-over-persuasion-psychology`
- `spec-kit--agent-capability--platform-slash-command-support`

## Effectiveness

### Evidence of Effectiveness
The `specify preset resolve` command (presets/README.md line 45) allows users to inspect which template a name resolves to, providing transparency and debuggability. The explicit "override, don't merge" rule eliminates partial-override edge cases. The priority numbering system for presets provides fine-grained control when multiple presets are stacked.

### Potential Weaknesses
The resolution stack is opaque to the LLM — it loads whatever template the CLI provides without awareness of which tier it came from. If a preset overrides a core template with an incompatible structure, the LLM has no mechanism to detect or report the incompatibility. The framework relies on preset authors maintaining structural compatibility with core templates.

### Comparable Approaches
No other analyzed framework has an equivalent multi-tier template resolution system. BMAD uses persona-specific configuration but without a formal override stack. Get-Shit-Done and Superpowers use fixed templates without override mechanisms. Spec Kit's approach is unique in supporting customizable template hierarchies.
