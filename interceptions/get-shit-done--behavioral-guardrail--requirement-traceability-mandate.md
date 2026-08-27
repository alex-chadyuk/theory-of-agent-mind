# Interception: Requirement Traceability Mandate

## Metadata
- **Framework**: get-shit-done
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Plans that miss requirements or include untracked work
- **Delivery Mechanism**: template-design
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 415, 481, 586
- **Quote**:
> requirements: [] # REQUIRED — Requirement IDs from ROADMAP this plan addresses. MUST NOT be empty.
>
> Every roadmap requirement ID MUST appear in at least one plan. Plans with an empty `requirements` field are invalid.
>
> CRITICAL: Every requirement ID MUST appear in at least one plan.

## The Interception

### Trigger
Plan creation and validation. Every plan must list requirement IDs from ROADMAP.md in its `requirements` frontmatter field. The field must not be empty, and every requirement from the roadmap must appear in at least one plan.

### Redirect
If a requirement ID is missing from all plans: create a plan that addresses it. If a plan has an empty requirements field: it's invalid and must be revised to link to a requirement. This creates bidirectional traceability — from requirements to plans and from plans to requirements.

### Mechanism
Template design — the `requirements` frontmatter field is a required structural element. The plan-checker validates that all requirement IDs from ROADMAP.md appear across the plan set. The planner's Step 0 explicitly reads requirement IDs from ROADMAP.md and distributes them across plans.

## Failure Mode Analysis

### What Goes Wrong Without This
Two failure modes:
1. **Missed requirements**: The planner creates plans that address most but not all requirements. The missed requirement is never implemented, and the omission isn't caught until manual review (if ever).
2. **Untracked work**: The planner creates plans that address work not in the requirements. This scope creep may produce useful features but diverges from the user's roadmap, consuming budget on unplanned work.

### How Common Is This Failure
Common for missed requirements — LLMs can lose track of items in lists, especially when decomposing a long requirements list into multiple plans. Less common for untracked work, but the bidirectional traceability catches both.

### Model Specificity
Applies to all LLMs. List tracking errors are more common in longer requirement lists and with less capable models.

## Layering

### Layer Depth
First-order behavioral guardrail — structural enforcement via required frontmatter field and validation.

### Related Interceptions
- Artifact pipeline precedence (ROADMAP requirements constrain plans)
- User decision fidelity enforcement (requirements implement user decisions)
- Must-haves forced derivation (must_haves verify requirements are met)

### Guards Pattern
- Goal-backward verification (verification targets derive from requirements)
- Plan-check-replan loop (checker validates requirement coverage as a quality dimension)

### Based On Assumption
- Spec-driven development outperforms ad-hoc (requirements are the authoritative scope)
- Every transition requires verification (requirement traceability enables verification)

## Effectiveness

### Evidence of Effectiveness
The triple emphasis (required field + validation rule + Step 0 extraction) shows the authors consider this critical. The plan-checker's `requirement_coverage` dimension provides automated enforcement. The bidirectional nature (every requirement in a plan, every plan referencing requirements) prevents both omissions and scope creep.

### Potential Weaknesses
1. Requirements may be poorly defined in ROADMAP.md, making traceability meaningless
2. A plan can list a requirement ID without actually addressing it (traceability ≠ implementation)
3. Requirement IDs must be stable across plan revisions
4. Adding requirements after initial planning requires plan revision

### Comparable Approaches
- Superpowers doesn't implement requirement traceability. Its pipeline-with-hard-gates model relies on phase completion rather than requirement tracking.
