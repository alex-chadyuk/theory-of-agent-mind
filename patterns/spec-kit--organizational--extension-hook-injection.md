# Pattern: Extension Hook Injection Points

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 26-56
- **Quote**:
> **Check for extension hooks (before specification)**:
> - Check if `.specify/extensions.yml` exists in the project root.
> - If it exists, read it and look for entries under the `hooks.before_specify` key
> - Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
> - For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
>   - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
>   - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
> - For each executable hook, output the following based on its `optional` flag:
>   - **Optional hook** (`optional: true`): Present as suggestion
>   - **Mandatory hook** (`optional: false`): Auto-execute with EXECUTE_COMMAND

### Additional Occurrences
- **templates/commands/specify.md, lines 219-246**: After-specify hooks (identical pattern)
- **templates/commands/plan.md, lines 28-59**: Before-plan hooks
- **templates/commands/plan.md, lines 78-105**: After-plan hooks
- **templates/commands/tasks.md, lines 27-57**: Before-tasks hooks
- **templates/commands/tasks.md, lines 100-127**: After-tasks hooks
- **templates/commands/implement.md, lines 19-48**: Before-implement hooks
- **templates/commands/implement.md, lines 174-201**: After-implement hooks

## Pattern Description

Every pipeline stage in Spec Kit has two injection points: `before_<stage>` and `after_<stage>`. These are defined in `.specify/extensions.yml` and checked by each command before and after its main execution. Hooks can be mandatory (auto-executed) or optional (presented as suggestions). Each hook has an `enabled` flag and an optional `condition` expression.

This creates a fully extensible pipeline where third-party extensions can inject behavior at every stage boundary without modifying the core commands. The pattern appears identically in all 4 main pipeline commands (specify, plan, tasks, implement), creating 8 injection points (4 before + 4 after).

## Underlying Theory

A fixed pipeline cannot anticipate all project-specific needs. Some projects need security scans before implementation, code formatting after planning, or custom validation between stages. Rather than building every possible feature into the core framework, the hook system allows the pipeline to be extended at well-defined points.

The mandatory/optional distinction allows extension authors to decide whether their hook is critical (must run) or advisory (user decides). The condition mechanism (deferred to a HookExecutor) allows conditional activation without the agent needing to evaluate complex expressions.

## Mechanism

### Structure
For each pipeline stage:
1. Check if `.specify/extensions.yml` exists
2. If exists: read hooks under `hooks.before_<stage>` key
3. Filter out disabled hooks (`enabled: false`)
4. For each enabled hook without a condition (or null/empty condition):
   a. If `optional: true`: present as suggestion with command path
   b. If `optional: false`: auto-execute with EXECUTE_COMMAND
5. Hooks with non-empty conditions: skip (defer to HookExecutor)
6. Execute main command logic
7. Repeat steps 1-5 for `hooks.after_<stage>` key

### Enforcement
- The hook-checking code is copy-pasted identically into every command template
- Silent failure: if YAML is invalid or file is missing, the command proceeds without hooks
- Mandatory hooks block main execution until they complete ("Wait for the result of the hook command before proceeding")

### Variations
- **Mandatory hooks**: Auto-execute, block pipeline until complete
- **Optional hooks**: Presented as suggestions, user decides
- **Conditional hooks**: Skipped by the agent, deferred to HookExecutor implementation
- All 4 pipeline stages have both before and after hooks (8 injection points total)

## Cross-References

### Relies On Assumptions
- That extension developers will correctly implement hooks
- That the HookExecutor implementation exists for conditional hooks

### Protected By Interceptions
- Silent failure on missing/invalid YAML prevents hook system issues from blocking the pipeline
- The enabled/disabled flag allows quick deactivation of problematic hooks

### Composes With Patterns
- spec-kit--organizational--linear-pipeline-with-soft-gates (hooks extend the pipeline at its boundaries)
- spec-kit--organizational--template-resolution-layering (extensions are part of the layered override system)

### Instances Across Frameworks
- Superpowers has no extension/hook system
- Get-Shit-Done has no extension/hook system
- Spec Kit's hook system is unique among analyzed frameworks

### Theory Linkage
Implements the Open-Closed Principle applied to agent pipelines: the pipeline is closed for modification (core commands are fixed) but open for extension (hooks allow injecting new behavior). This is the classic middleware/plugin pattern from web frameworks (Express.js middleware, Django middleware, etc.) applied to an agent orchestration pipeline.

## Economic Attributes
- **Cost Tier**: low per hook check (reading a YAML file), variable per hook execution
- **When to Skip**: Automatically skipped when no extensions.yml exists
- **Tradeoff**: Flexibility at the cost of complexity -- users must understand the hook system to extend the pipeline, and poorly written hooks could disrupt the pipeline flow
