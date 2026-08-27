# Pattern: Configurable Automation Boundary via Extension Hooks

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: automation-boundary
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
> - For each executable hook, output the following based on its `optional` flag:
>   - **Optional hook** (`optional: true`): [displays suggestion]
>   - **Mandatory hook** (`optional: false`): [auto-executes]

### Additional Occurrences
- Every core command has before/after hook check blocks:
  - **specify.md, lines 26-56 and 218-246**: before_specify and after_specify hooks
  - **plan.md, lines 28-59 and 77-105**: before_plan and after_plan hooks
  - **tasks.md, lines 28-57 and 100-127**: before_tasks and after_tasks hooks
  - **implement.md, lines 18-48 and 173-201**: before_implement and after_implement hooks
- **knowledge-base/frameworks/spec-kit.md, lines 165-168**: "Extension hooks (before_*/after_*) | Hook | Before/after each SDD phase | Allow extensions to inject pre/post processing at every pipeline stage"
- **README.md**: The community extension catalog lists 30+ extensions including Fleet Orchestrator (multi-phase orchestration), MAQA (multi-agent QA), Checkpoint (mid-implementation commits), Cleanup (post-implementation quality gate).

## Pattern Description

Spec Kit's extension hook system places the automation boundary itself under user control. Every core command checks for registered hooks at two points: before execution (before_*) and after completion (after_*). Each hook is classified as either mandatory (`optional: false`, auto-executes) or optional (`optional: true`, displayed as suggestion). Hooks can also be enabled/disabled and can have conditions.

This means the automation boundary -- the line between what the agent does automatically and what requires human initiation -- is not fixed by the framework. Users can:

1. **Expand automation**: Register mandatory hooks that auto-execute quality checks, commit changes, or trigger notifications at every phase boundary. This effectively adds automatic processing between phases without human intervention.

2. **Add advisory checkpoints**: Register optional hooks that suggest additional actions without requiring them. This adds decision points without adding latency.

3. **Chain phases**: Extensions like Fleet Orchestrator and Conduct use hooks to auto-chain commands, effectively creating an autonomous pipeline from what was a manual one.

4. **Leave unchanged**: If no extensions are installed, the hook system is silent and the default handoff-based manual checkpoints apply.

The economic implications are profound: the same framework can operate as a fully manual pipeline (zero extensions), a semi-automated pipeline (some mandatory hooks), or a nearly fully automated pipeline (orchestration extensions that chain all phases). The user pays for automation by accepting reduced control -- a direct cost-control tradeoff.

## Underlying Theory

Spec Kit recognizes that the optimal automation level varies by team, project, and context:

- **Solo developer on a prototype**: Wants maximum automation to minimize overhead. Fleet Orchestrator or Conduct extensions enable near-autonomous pipeline execution.
- **Enterprise team with compliance requirements**: Wants mandatory quality gates at every boundary. DocGuard or custom compliance hooks enforce this.
- **Open-source project with contributors**: Wants advisory suggestions but manual control. Optional hooks with descriptions guide without constraining.

Rather than choosing one automation level for all users, the framework makes the automation boundary a configurable parameter. This is an economic optimization: it avoids the cost of either too much automation (reduced oversight) or too little (excessive manual overhead) by letting each user find their own optimum.

## Mechanism

### Structure
```
Hook registration (extensions.yml):
  hooks:
    before_specify:
      - command: /extension.lint-requirements
        optional: false          # mandatory -- auto-executes
        enabled: true
    after_plan:
      - command: /extension.notify-team
        optional: true           # advisory -- displays suggestion
        enabled: true
    before_implement:
      - command: /extension.security-scan
        optional: false          # mandatory gate
        condition: "has_security_checklist"  # conditional execution

Hook execution in each command:
  1. Check if extensions.yml exists
  2. Read hooks for current phase (before_* or after_*)
  3. Filter by enabled status
  4. For each hook:
     - Mandatory (optional: false): auto-execute, wait for result
     - Optional (optional: true): display suggestion with command
  5. Proceed with main command (for before_ hooks) or report completion (for after_ hooks)
```

### Enforcement
- **Structural**: Hook checking is embedded in every core command's Pre-Execution Checks and post-completion sections
- **Silent degradation**: If extensions.yml does not exist or cannot be parsed, hooks are silently skipped
- **Binary classification**: Each hook is either mandatory (auto-execute) or optional (suggest) -- no intermediate enforcement level
- **Condition evaluation**: Hooks with non-empty conditions are skipped by the command and deferred to a HookExecutor implementation, adding another configurability dimension

### Variations
- **Zero extensions**: Default state. All commands follow manual handoff pattern.
- **Advisory extensions**: Optional hooks suggest additional actions (notifications, reports, dashboards)
- **Gate extensions**: Mandatory hooks add quality gates (security scans, linting, compliance checks)
- **Orchestration extensions**: Fleet Orchestrator, Conduct, MAQA fundamentally change the pipeline execution model from manual to automated

## Cross-References

### Relies On Assumptions
- That users can correctly configure their desired automation level
- That mandatory hooks are trustworthy enough for automatic execution
- That the hook system's binary classification (mandatory/optional) is sufficient granularity

### Protected By Interceptions
- Silent skip on missing or invalid extensions.yml prevents hook system failures from blocking the pipeline
- The enabled/disabled flag provides a per-hook kill switch
- Condition evaluation is deferred to a HookExecutor, preventing the command from executing hooks in inappropriate contexts

### Composes With Patterns
- spec-kit--economic--handoff-based-human-checkpoints (hooks modify the checkpoint behavior)
- spec-kit--economic--soft-checklist-gates (mandatory hooks can create harder gates than the core framework provides)
- spec-kit--economic--optional-quality-layers (extensions add quality layers beyond the core set)

### Instances Across Frameworks
- **Superpowers**: Has no extension hook system. The automation boundary is fixed by the framework author. Users cannot add or remove automation checkpoints.
- **Get-Shit-Done (GSD)**: Has no user-configurable hook system. The orchestrator's behavior (deviation rules, checkpoint pauses) is defined in the framework's system prompt, not in user configuration files. Users modulate behavior through discovery levels rather than hooks.

### Theory Linkage
Implements the "meta-configurability" design pattern -- instead of configuring specific behaviors, the user configures the degree of automation itself. This is analogous to auto-scaling in cloud computing: rather than setting a fixed server count, the user defines the scaling policy. Spec Kit's hook system lets users define their automation policy rather than choosing from a fixed menu.

## Economic Attributes
- **Cost Tier**: variable -- from zero (no extensions) to potentially high (many mandatory hooks adding processing at every phase boundary)
- **When to Skip**: The hook system cannot be skipped per se, but having no extensions installed makes it a no-op. Users who want the leanest possible pipeline simply do not register hooks.
- **Tradeoff**: Maximum flexibility in automation level. Sacrifices predictability -- two projects using Spec Kit with different extension configurations have fundamentally different automation characteristics. Also sacrifices simplicity of the core framework (every command has hook-checking boilerplate).
