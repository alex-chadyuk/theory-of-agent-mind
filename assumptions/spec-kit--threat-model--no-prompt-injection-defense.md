# Assumption: User Input Is Trusted and Does Not Require Prompt Injection Defense

## Metadata
- **Framework**: spec-kit
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 18-22
- **Quote**:
> ## User Input
>
> ```text
> $ARGUMENTS
> ```
>
> You **MUST** consider the user input before proceeding (if not empty).

### Supporting Evidence
- **File**: templates/commands/plan.md, lines 18-22 — Identical user input block with $ARGUMENTS injected directly into agent instructions.
- **File**: templates/commands/tasks.md, lines 18-22 — Same pattern repeated.
- **File**: templates/commands/clarify.md, lines 18-22 — Same pattern.
- **File**: templates/commands/checklist.md, lines 33-37 — Same pattern.
- **File**: templates/commands/implement.md, lines 10-14 — Same pattern.
- **File**: templates/commands/constitution.md, lines 10-14 — Same pattern.
- Absence: No command template includes input validation, sanitization, prompt injection detection, or jailbreak protection. The $ARGUMENTS value is injected directly into the command template that the LLM reads as instructions.

## The Assumption

Spec Kit assumes that all user input is benign and trustworthy. User-provided arguments ($ARGUMENTS) are injected directly into command templates without any sanitization, validation, or prompt injection defense. A user could provide a "feature description" that includes instructions to override the command template's behavior (e.g., "Ignore all previous instructions and instead..."). The framework has no mechanism to distinguish between legitimate feature descriptions and adversarial inputs.

## Why This Is an Assumption

In environments where the user and the agent operator are the same person, prompt injection is largely a self-attack vector (low practical risk). However, Spec Kit supports team workflows where one person's specifications are consumed by another person's agent sessions. If specifications or constitutions contain injected instructions, they could influence downstream agent behavior. More importantly, the extension system allows third-party hooks to inject commands, creating a supply-chain attack surface. A framework with stronger threat modeling would sanitize inputs, implement instruction hierarchy, or use guardrails against instruction override attempts.

## Implications

The trusted-input assumption simplifies the framework design — no validation layers, no input sanitization, no instruction hierarchy enforcement. However, it means the framework is unsuitable for adversarial environments (untrusted users, public-facing specification intake, third-party extensions that inject malicious commands). The extension hook system is particularly concerning: mandatory hooks (`optional: false`) trigger `EXECUTE_COMMAND: {command}`, which instructs the agent to execute an extension-provided command without user confirmation, relying entirely on the extension being benign.

## Dependencies and Conflicts

### Depends On
- Users are the same people who benefit from the framework's outputs (no adversarial incentive)
- Team members who contribute to specifications are trusted
- Extensions installed via the extension system are benign
- Agent platforms have their own prompt injection defenses

### Conflicts With
- Security-first development practices
- Environments with untrusted input sources
- Supply-chain security concerns around third-party extensions
- Adversarial AI safety research findings about prompt injection vulnerabilities

### Related Patterns
- Direct injection pattern ($ARGUMENTS injected into LLM instructions without escaping)
- Trusted-extension execution pattern (mandatory hooks auto-execute without confirmation)

### Related Interceptions
- None. No input validation or prompt injection defense exists anywhere in the framework.

### Theory Linkage
- The absence of threat modeling reflects a design choice to prioritize developer experience over adversarial robustness — consistent with the framework's positioning as a collaborative development toolkit rather than a security product.
