# Interception: Extension Hook Checking

## Metadata
- **Framework**: Spec Kit
- **Type**: attention-director
- **Target Failure Mode**: LLMs skipping customization hooks that project configuration requires
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 26-56
- **Quote**:
> **Check for extension hooks (before specification)**:
> - Check if `.specify/extensions.yml` exists in the project root.
> - If it exists, read it and look for entries under the `hooks.before_specify` key
> - If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
> - Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
> - For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
>   - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
>   - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation

- **File**: templates/commands/implement.md
- **Lines**: 18-48
- **Quote**: (Identical hook-checking structure for `hooks.before_implement`)

## The Interception

### Trigger
Activates at both the beginning and end of every command that supports hooks (specify, plan, tasks, implement). The trigger is the command execution boundary — hooks must be checked before any command-specific work begins and after it completes.

### Redirect
Forces the agent to pause and check for project-configured extensions before proceeding with default behavior. Mandatory hooks must be executed before the command continues; optional hooks are presented to the user for manual invocation. This ensures that organizational customizations (compliance checks, additional validations, notification hooks) are never silently skipped.

### Mechanism
Prompt text providing a detailed hook-checking algorithm embedded in every hookable command template. The algorithm includes: file existence check, YAML parsing, enabled/disabled filtering, condition field handling, and output formatting differentiated by optional/mandatory status. The consistent structure across commands ensures uniform hook behavior.

## Failure Mode Analysis

### What Goes Wrong Without This
Project-configured extensions (compliance checks, security scans, notification hooks) are silently skipped. An organization that installed a "security-review" extension expecting it to run before every implementation finds it never executes because the agent went straight to code generation.

### How Common Is This Failure
Common in environments with customized workflows. LLMs naturally focus on the primary task (generating a spec, implementing tasks) and skip pre/post-processing steps unless explicitly instructed. The detailed, step-by-step hook-checking algorithm suggests that a simpler instruction ("check for hooks") was insufficient.

### Model Specificity
Applies to all LLMs. The complexity of the hook-checking logic (YAML parsing, field filtering, condition deferral) may be more reliably executed by more capable models. Simpler models may struggle with the YAML parsing step. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order attention director. The condition deferral mechanism ("do not attempt to interpret or evaluate hook condition expressions") is a security-adjacent feature that prevents the agent from being manipulated through crafted condition expressions — a form of layered defense.

### Related Interceptions
- Extension hook condition deferral (security countermeasure embedded within this attention director)
- Prerequisite script execution (parallel pre-execution check)
- User input primacy (hooks and user input both take priority over default behavior)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`

### Based On Assumption
- `spec-kit--agent-capability--platform-slash-command-support`
- `spec-kit--agent-capability--shell-execution-as-primitive`

## Effectiveness

### Evidence of Effectiveness
The consistent deployment across all hookable commands (specify, plan, tasks, implement) with identical structure demonstrates systematic design. The enabled/disabled field with "enabled by default" semantics follows the convention established in the assumptions (`absent-equals-enabled`). The YAML parse failure handling ("skip hook checking silently and continue normally") provides graceful degradation.

### Potential Weaknesses
The hook-checking logic is complex (approximately 30 lines of procedural instructions per command). LLMs may simplify or skip steps, particularly the condition deferral logic. There is no verification that the agent actually executed the hook-checking algorithm — the agent could claim "no hooks found" without actually checking. Also, the duplication of identical hook-checking logic across multiple command files creates a maintenance burden and potential for drift.

### Comparable Approaches
No other analyzed framework has an equivalent extension hook system. BMAD uses persona-specific configuration but not runtime hooks. Get-Shit-Done and Superpowers have fixed pipeline stages without extension points. Spec Kit's hook system is unique in supporting user-configured pre/post-execution behavior.
