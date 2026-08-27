# Pattern: Soft Checklist Gates (Human-Override Checkpoints)

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 54-79
- **Quote**:
> **Check checklists status** (if FEATURE_DIR/checklists/ exists):
>   - Scan all checklist files in the checklists/ directory
>   - For each checklist, count: Total items... Completed items... Incomplete items...
>   - **If any checklist is incomplete**:
>     - Display the table with incomplete item counts
>     - **STOP** and ask: "Some checklists are incomplete. Do you want to proceed with implementation anyway? (yes/no)"
>     - Wait for user response before continuing
>     - If user says "no" or "wait" or "stop", halt execution
>     - If user says "yes" or "proceed" or "continue", proceed to step 3

### Additional Occurrences
- **templates/commands/specify.md, lines 166-181**: The specification quality validation runs up to 3 iterations. If items still fail after 3 iterations, the framework "documents remaining issues in checklist notes and warns user" rather than blocking -- a soft gate.
- **templates/commands/analyze.md, lines 155-163**: The analyze command recommends actions ("If CRITICAL issues exist: Recommend resolving before /speckit.implement") but does not block implementation. It is purely advisory.
- **templates/commands/plan.md, lines 68-69**: "Evaluate gates (ERROR if violations unjustified)" -- the plan command has the closest thing to a hard gate, but even here, constitutional violations can be justified with documentation.
- **templates/commands/clarify.md, lines 25**: Skipping clarify triggers a warning but not a block.

## Pattern Description

Spec Kit uses "soft gates" throughout its pipeline -- checkpoints that warn about quality issues and ask for human confirmation but can always be overridden. The implement command's checklist gate is the canonical example: it stops, displays a table of incomplete checklists, and asks "Do you want to proceed anyway?" The human can always say "yes."

This is fundamentally different from hard gates (which block progression regardless of human desire) and from no gates (which allow silent passage). Soft gates impose a minimum cost: the human must consciously acknowledge the risk. But they impose no maximum cost: the human can override and accept the risk at any time.

The economic logic is: the cost of blocking a human who has a good reason to proceed (deadline pressure, known false positive, intentional scope reduction) exceeds the cost of letting a human proceed with awareness of the risk. Soft gates optimize for informed decision-making rather than enforcement.

## Underlying Theory

Spec Kit's soft-gate philosophy reflects a belief that the framework cannot fully understand the user's context. A checklist item might be incomplete because:
1. It is genuinely unresolved (high risk) -- the user should stop and fix it
2. It is a known false positive (zero risk) -- the user should proceed
3. It was intentionally descoped (accepted risk) -- the user should proceed with awareness
4. It will be addressed post-implementation (deferred risk) -- the user should proceed with a plan

A hard gate would block all four scenarios. A soft gate allows the human to differentiate between them. The framework trusts the human's judgment about their own context while ensuring the human has full information.

## Mechanism

### Structure
```
Soft Gate Pattern:
  1. Check quality condition (checklist completeness, validation pass, constitution compliance)
  2. If condition fails:
     a. Display detailed status (table, item counts, specific issues)
     b. STOP execution
     c. Ask human: "Do you want to proceed anyway? (yes/no)"
     d. If "yes": proceed (with risk acknowledged)
     e. If "no": halt execution
  3. If condition passes: proceed silently

Gate instances in pipeline:
  - specify: validation loop (max 3 iterations, then soft warn)
  - plan: constitution check (ERROR on unjustified violations -- closest to hard gate)
  - implement: checklist completeness check (soft gate with yes/no override)
  - analyze: advisory report only (softest -- no blocking, just recommendations)
```

### Enforcement
- **implement.md**: The checklist gate STOPs and waits for an explicit yes/no. This is not a notification that scrolls by -- it requires user action.
- **specify.md**: The validation loop self-limits to 3 iterations, then falls through with warnings. The human sees the issues but is not blocked.
- **plan.md**: Constitution violations produce ERRORs, but violations can be "justified" with documentation -- making even this gate soft in practice.

### Variations
- **No checklists created**: If the user never runs `/speckit.checklist`, the implement gate is silently skipped (no checklists exist to check). This makes the gate entirely opt-in.
- **All checklists complete**: The gate displays a pass table and proceeds automatically.
- **Multiple checklists, mixed status**: Each checklist is shown individually, giving the human granular information about which quality domains are incomplete.
- **Extension-added gates**: Extensions can add before/after hooks that could implement hard gates, but the core framework uses only soft gates.

## Cross-References

### Relies On Assumptions
- That humans will read the gate output and make informed decisions (not rubber-stamp "yes")
- That the cost of blocking false positives exceeds the cost of allowing true positives to pass
- That humans have context the framework lacks (deadlines, acceptable risk levels, known false positives)

### Protected By Interceptions
- The STOP-and-ask mechanism ensures the human sees the issue (it is not a passive notification)
- The detailed status table provides the information needed for an informed decision
- The analyze command's severity classification (CRITICAL/HIGH/MEDIUM/LOW) helps humans prioritize

### Composes With Patterns
- spec-kit--economic--handoff-based-human-checkpoints (soft gates are one mechanism within the checkpoint pattern)
- spec-kit--economic--optional-quality-layers (checklists are optional, so the gate is effectively opt-in)
- spec-kit--economic--constitution-as-amortized-investment (constitution checks are the closest to hard gates in the framework)

### Instances Across Frameworks
- **Superpowers**: Uses hard gates. Delete-and-restart is mandatory for failed implementation attempts. TDD is "NON-NEGOTIABLE." The two-stage review blocks completion until both stages pass. There is no "proceed anyway" option for quality failures.
- **Get-Shit-Done (GSD)**: Uses a hybrid approach. Deviation rules allow the agent to proceed autonomously in some cases, but the checkpoint-pause protocol requires explicit confirmation. The orchestrator can make hard-stop decisions that the user cannot override without restarting the session.

### Theory Linkage
Implements the "consent-based governance" model from organizational design. The framework provides transparency (detailed status) and consent mechanisms (yes/no) rather than enforcement (hard blocks). This is analogous to advisory compliance frameworks in regulated industries, where the audit finds issues but management decides whether to remediate immediately or accept the risk.

## Economic Attributes
- **Cost Tier**: low -- soft gates add minimal overhead (one status display + one yes/no decision), far less than hard gates that require full remediation before proceeding
- **When to Skip**: If no checklists are created, the gate is automatically skipped. Users who want no gates simply do not create checklists.
- **Tradeoff**: Informed human override capability at every quality checkpoint. Sacrifices guaranteed minimum quality -- a user who always says "yes" to soft gates gets no quality benefit. The framework bets that the information display (status table, severity classification) is sufficient to influence human behavior without coercion.
