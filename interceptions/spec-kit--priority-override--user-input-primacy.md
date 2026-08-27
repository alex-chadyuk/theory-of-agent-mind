# Interception: User Input Primacy

## Metadata
- **Framework**: Spec Kit
- **Type**: priority-override
- **Target Failure Mode**: LLMs ignoring user-provided context and executing commands with only default behavior
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 22
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

- **File**: templates/commands/clarify.md
- **Lines**: 19
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

- **File**: templates/commands/checklist.md
- **Lines**: 34
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

- **File**: templates/commands/analyze.md
- **Lines**: 14
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

- **File**: templates/commands/implement.md
- **Lines**: 14
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

- **File**: templates/commands/tasks.md
- **Lines**: 14
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

## The Interception

### Trigger
Activates at the start of every command execution when the `$ARGUMENTS` variable contains user-provided text. The trigger is the presence of non-empty user input. The MUST keyword signals an unconditional obligation.

### Redirect
The agent must factor user input into its execution before following the default command flow. This means user-provided context (technology preferences, scope constraints, specific instructions) takes precedence over the template's default behavior. For example, if the user types `/speckit.specify add authentication with SAML`, the "with SAML" context must influence the specification even though the template's defaults suggest "Standard session-based or OAuth2 for web apps."

### Mechanism
Identical prompt text placed at the top of every command template, immediately after the user input block. The placement ensures the agent processes this directive before reaching any command-specific logic. The `(if not empty)` guard prevents the agent from stalling on empty input. The bold **MUST** keyword signals unconditional obligation.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent ignores user context and executes the command using only default template behavior. A user typing `/speckit.specify add real-time collaboration with WebSocket support` gets a generic specification that does not mention real-time features or WebSocket requirements. The command becomes a one-size-fits-all template filler rather than a context-sensitive generator.

### How Common Is This Failure
Moderately common. LLMs processing long command templates can lose sight of the user's original input, especially when the template provides detailed default behavior. The fact that every command includes this identical directive suggests it was recognized as a cross-cutting concern requiring systematic reinforcement.

### Model Specificity
Applies to all LLMs. Long context templates can cause models to "forget" earlier input, a known context window attention pattern. No evidence of model-specific tuning, though models with shorter effective attention spans may be more prone to this failure.

## Layering

### Layer Depth
First-order priority override. The uniform placement across all commands creates a systematic defense rather than a per-command fix.

### Related Interceptions
- Constitution supremacy (higher-priority override; constitution still overrides user input on governance matters)
- Template resolution precedence (structural-level override; templates determine command structure)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`

### Based On Assumption
- `spec-kit--user-interaction--user-as-pipeline-orchestrator`
- `spec-kit--user-interaction--users-provide-what-not-how`

## Effectiveness

### Evidence of Effectiveness
The identical phrasing across all commands suggests a standardized pattern that was validated once and replicated systematically. The early placement (always the first section after frontmatter) maximizes the likelihood that the agent processes it before default behavior takes hold.

### Potential Weaknesses
The directive says "consider" but does not specify how to resolve conflicts between user input and template defaults. If a user requests something that conflicts with the template's constraints (e.g., requesting implementation details in a specification), the agent has ambiguous guidance about which takes precedence. Constitution supremacy handles governance conflicts, but non-governance conflicts between user input and template design remain underspecified.

### Comparable Approaches
Get-Shit-Done uses "user decision fidelity enforcement" which explicitly records and replays user decisions. Superpowers uses a three-tier hierarchy where user instructions have a specific precedence level. BMAD passes user input through persona-appropriate filtering. Spec Kit's approach is the simplest — a universal "consider the input" directive — but also the least precise about conflict resolution.
