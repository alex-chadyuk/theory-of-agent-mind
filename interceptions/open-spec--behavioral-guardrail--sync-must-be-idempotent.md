# Interception: Sync MUST Be Idempotent (Operation-Discipline Guardrail)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Re-application drift — when the agent applies delta-spec changes to main specs, a second run could produce different output (duplicate scenarios, doubled-up modifications, accumulated edits) because the agent does not check whether its changes were already applied
- **Delivery Mechanism**: prompt-text (single-line guardrail in the Guardrails section, paired with intelligent-merging principle)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/sync-specs.ts`
- **Lines**: 134-139
- **Quote**:
> **Guardrails**
> - Read both delta and main specs before making changes
> - Preserve existing content not mentioned in delta
> - If something is unclear, ask for clarification
> - Show what you're changing as you go
> - The operation should be idempotent - running twice should give same result

- **File**: `src/core/templates/workflows/sync-specs.ts`
- **Lines**: 51-54 (companion conditional logic)
- **Quote**:
>      **ADDED Requirements:**
>      - If requirement doesn't exist in main spec → add it
>      - If requirement already exists → update it to match (treat as implicit MODIFIED)

- **File**: `src/core/templates/workflows/sync-specs.ts`
- **Lines**: 109-114 (Key Principle)
- **Quote**:
> **Key Principle: Intelligent Merging**
>
> Unlike programmatic merging, you can apply **partial updates**:
> - To add a scenario, just include that scenario under MODIFIED - don't copy existing scenarios
> - The delta represents *intent*, not a wholesale replacement
> - Use your judgment to merge changes sensibly

## The Interception

### Trigger
Always-on within `sync-specs` skill invocations. Pattern-matched against the trajectory: agent reads delta + main spec, naively appends new requirements/scenarios without checking existence, producing duplicates on second run. Triggers especially when:
- The same change is synced twice (e.g., once via skill, once via archive's auto-sync prompt).
- Two changes touching overlapping requirements are synced in succession.
- An interrupted sync is resumed.

### Redirect
The naive-merge action is redirected to *check-then-merge*. Before adding any requirement or scenario, the agent must:
1. Read the main spec to understand current state.
2. For each delta operation, check whether it has already been applied.
3. If applied, treat as no-op or as implicit-MODIFIED.
4. Only mutate if the change is genuinely new.

The companion `ADDED → if exists, treat as MODIFIED` rule (lines 51-54) is the redirect's concrete instantiation: the framework anticipates that ADDED requirements may already exist and provides a non-destructive fallback.

### Mechanism
Multi-pattern delivery:
1. *Idempotency rule* (line 139): `running twice should give same result` — names the property the agent must preserve.
2. *Read-first rule* (line 135): `Read both delta and main specs before making changes` — required precondition that enables existence-checking.
3. *Preservation rule* (line 136): `Preserve existing content not mentioned in delta` — names the most common idempotency violation (the delta does not reference content X, the agent assumes X should be removed).
4. *Conditional ADD/MODIFY logic* (lines 51-54): the agent has a clear rule for the "exists" case.
5. *Show-as-you-go rule* (line 138): per-change announcement makes idempotency violations visible to the user during the operation.

The mechanism's distinctive feature is *naming the property* (idempotent) rather than enumerating disallowed actions. This puts the burden on the agent to reason about whether its action satisfies the property, which is harder than rule-following but more general.

## Failure Mode Analysis

### What Goes Wrong Without This
Without idempotency discipline, the second run of sync-specs on the same change produces:

Run 1:
```markdown
### Requirement: Export
The system SHALL allow data export.
#### Scenario: CSV export
- WHEN user clicks Export
- THEN system writes CSV
```

Run 2 (delta applied again):
```markdown
### Requirement: Export
The system SHALL allow data export.
The system SHALL allow data export.    ← duplicate
#### Scenario: CSV export
- WHEN user clicks Export
- THEN system writes CSV
#### Scenario: CSV export              ← duplicate
- WHEN user clicks Export
- THEN system writes CSV
```

The duplicate-detection logic in `validator.ts` (referenced in the framework report as `findMainSpecStructureIssues`) catches some of these structurally, but the duplicate-content cases (same heading text, same body) are difficult to distinguish from legitimate near-duplicates. The cleanest defense is *don't produce duplicates in the first place*.

A more subtle failure: the agent runs sync-specs, makes changes, the user edits the main spec slightly, then sync-specs runs again. A non-idempotent agent would re-apply its changes, partially overwriting the user's edit.

### How Common Is This Failure
Common in agentic merge contexts. LLMs tend toward "do the thing the prompt says" without considering whether the action is repeated. The framework's choice to *name the property* (rather than just listing rules) suggests calibration against observed re-run drift.

### Model Specificity
Universal but stronger in models with weak state-tracking. Idempotency requires reasoning about "have I done this before?" which is exactly the kind of meta-reasoning LLMs struggle with absent explicit prompting.

## Layering

### Layer Depth
First-order interception against re-application drift. The companion conditional logic (ADDED→exists→MODIFIED) is a meta-layer: it gives the agent a *concrete behavior* for the "already done" case rather than relying on the abstract idempotency property alone.

### Related Interceptions
- `open-spec--thought--anti-fabrication-use-contextfiles` — adjacent state-respecting discipline
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader pattern of CLI emitting authoritative state

### Guards Pattern
Guards the *intelligent-merge* pattern (lines 109-114). The pattern's value depends on the agent making *minimal* edits; idempotency is the property that ensures minimality holds across re-runs.

### Based On Assumption
- LLMs do not naturally check pre-state before making mutating changes
- "Run twice" is a realistic scenario (interrupted runs, double-trigger from archive flow, parallel agent sessions)
- Naming the property (idempotent) plus the concrete same-result test makes the rule operational

## Effectiveness

### Evidence of Effectiveness
- The conditional `if exists, treat as implicit MODIFIED` rule (lines 51-54) is a deliberate concrete handler for the most common idempotency-violating case.
- The "running twice should give same result" formulation is unusually direct — most framework prompts don't define correctness via property tests.
- The Preserve-existing-content rule (line 136) names the most common silent-violation pattern.

### Potential Weaknesses
- The agent's "judgment" for intelligent merging (line 114) is exactly where idempotency violations slip in — judgment-based merges are inherently variable.
- "Same result" is fuzzy: byte-identical? Structurally-identical? Semantically-equivalent? The rule doesn't specify, leaving room for sloppy interpretation.
- Idempotency is a global property that requires reasoning across multiple file states; LLMs may locally-comply (each individual edit is idempotent) while globally-violating (the sequence of edits is not).

### Comparable Approaches
- **BMAD**: step files have explicit "did you already do this?" checks at workflow boundaries. OpenSpec's idempotency rule serves the same purpose at a finer granularity (per-edit rather than per-step).
- **Spec Kit**: tasks tracking via filesystem checkboxes; no comparable per-merge rule because Spec Kit doesn't do agent-driven merges.
- **Claude Code**: no comparable rule.
