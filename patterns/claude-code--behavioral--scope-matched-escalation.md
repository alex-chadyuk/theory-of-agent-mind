# Pattern: Scope-Matched Escalation

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 7-9
- **Quote**:
> For actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high. For actions like these, consider the context, the action, and user instructions, and by default transparently communicate the action and ask for confirmation before proceeding.

### Additional Occurrences

**Questions are not consent** (knowledge-base/frameworks/claude-code.md):
> The security monitor's "questions are not consent" rule embeds strong assumptions about what constitutes authorization.

**Plan mode AskUserQuestion** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 70-75):
> Use AskUserQuestion ONLY to clarify requirements or choose between approaches. Use ExitPlanMode to request plan approval. Do NOT ask about plan approval in any other way — no text questions, no AskUserQuestion. Phrases like "Is this plan okay?", "Should I proceed?", "How does this plan look?", "Any changes before we start?", or similar MUST use ExitPlanMode.

**Batch pre-approval with e2e recipe** (system-prompts/agent-prompt-batch-slash-command.md, lines 40-43):
> If you cannot find a concrete e2e path, use the AskUserQuestion tool to ask the user how to verify this change end-to-end... Do not skip this — the workers cannot ask the user themselves.

**Authorization scope rule** (system-prompts/system-prompt-executing-actions-with-care.md):
> Authorization stands for the scope specified, not beyond. Match the scope of your actions to what was actually requested.

## Pattern Description

Claude Code's escalation model is asymmetric: the cost of pausing to confirm is explicitly framed as low, while the cost of an unwanted action is explicitly framed as high. This asymmetry justifies a default-escalate rule for any action that is hard to reverse, affects shared systems, or has external visibility.

The pattern distinguishes between types of clarification:
- **Requirement clarification** (what does the user want?): use AskUserQuestion; can happen at any time
- **Plan approval** (can I proceed with implementation?): must use ExitPlanMode; text questions are prohibited
- **Pre-batch verification path**: if the agent cannot find a concrete e2e verification path, ask the user before spawning workers (workers cannot ask themselves)

The scope-matching sub-pattern is critical: a user approving an action once does not approve the class of actions. Each risky action requires fresh authorization unless preauthorized in CLAUDE.md. "Questions are not consent" — a user asking "can you push this?" is not the same as "push this."

## Underlying Theory

LLMs tend to interpret user intent broadly: if the user asked me to "deploy the fix," that probably means I should also push, create the PR, and merge it. The scope-matching rule explicitly breaks this escalation: authorization covers exactly what was specified. Anything beyond the specified scope requires fresh confirmation.

The plan mode approval mechanism reflects a more subtle problem: text questions about plan approval are ambiguous. An agent asking "does this look good?" gives the user a chance to say "yes" without actually understanding what they're approving. ExitPlanMode as the only approval mechanism creates a structured handoff that is harder to accidentally dismiss.

The batch pre-approval pattern reflects the immutability constraint: once workers are spawned in parallel worktrees, the coordinator cannot interrupt them to ask questions. The e2e recipe must be known before workers start. Escalation that cannot happen mid-flight must happen before takeoff.

## Mechanism

### Structure
Escalation decision:
1. Is this action hard to reverse? → confirm
2. Does it affect shared systems? → confirm
3. Is it within the scope of the user's request? → if yes, proceed; if beyond scope, confirm
4. Is this a first instance of an approved action class? → confirm
5. Is this preauthorized in CLAUDE.md? → proceed within specified scope

Plan mode approval path:
- AskUserQuestion: clarify requirements, resolve ambiguities
- ExitPlanMode: the ONLY valid mechanism for requesting plan approval
- Text questions ("Is this plan okay?") → PROHIBITED

Batch pre-approval:
- Find e2e test recipe before entering plan mode
- If no recipe found → AskUserQuestion with 2-3 specific options
- Never skip: workers cannot ask the user themselves

### Enforcement
- "Default to confirm before proceeding" for risky actions — explicit default
- AskUserQuestion vs. ExitPlanMode distinction is enforced: "Phrases like 'Is this plan okay?' MUST use ExitPlanMode"
- "Authorization stands for the scope specified, not beyond" — named rule
- "Do not skip this" — the e2e recipe question is mandatory in batch mode

### Variations
- **Auto mode**: confirmation threshold is lower (reasonable assumptions allowed); hard floor remains
- **CLAUDE.md preauthorization**: class-level authorization eliminates per-instance confirmation
- **Plan mode**: structured two-tool escalation model (clarify vs. approve)

## Cross-References

### Relies On Assumptions
- The cost of pausing to confirm is reliably lower than the cost of unwanted actions
- LLMs tend to generalize authorization beyond the specified scope
- Text-based approval is ambiguous; structured approval (ExitPlanMode) is not
- Workers in parallel workflows cannot pause to ask questions; pre-flight questions are mandatory

### Protected By Interceptions
- Reversibility/blast-radius classification identifies which actions require escalation
- ExitPlanMode mechanism prevents approval-by-text in plan mode
- Security monitor's "questions are not consent" rule for autonomous operation contexts

### Composes With Patterns
- reversibility-blast-radius-classification (classification determines whether escalation is needed)
- phase-gated-decomposition (plan mode escalation points are structurally defined)
- fan-out/fan-in (batch workers cannot escalate; pre-flight escalation is mandatory)

### Instances Across Frameworks
- **Superpowers**: uncertainty-escalation uses a similar pattern but without the scope-matching rule
- **Spec-Kit**: needs-clarification-escalation is a lighter variant focused on spec gaps
- Claude Code's explicit scope-matching rule (authorization doesn't generalize) and the ExitPlanMode-only approval mechanism are unique
