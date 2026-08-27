# Pattern: Definition-of-Ready Two-Stage Gate

## Metadata
- **Framework**: AI-SDLC (RFC-0011)
- **Domain**: organizational
- **Pattern Type**: review-gate (with pipeline component)
- **Rigidity**: mandatory (`evaluationMode: enforce`)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/dor/composite.ts
- **Lines**: 1-21, 50-75
- **Quote**:
> Composite Stage A + Stage B evaluator.
>
> RFC-0011 Phase 2b (AISDLC-115.3). `evaluateIssueE2E()` is the end-to-end entry point: it runs Stage A, decides which gates need a Stage B verdict, dispatches Stage B via the injected spawner, merges per-gate verdicts, and produces a `RefinementVerdict` that maps 1:1 onto `spec/schemas/refinement-verdict.v1.schema.json`.
>
> Aggregation rules:
>   - Per-gate winner: Stage B's verdict wins for every gate in `STAGE_B_OWNED_GATES` and for any gate Stage A passed with non-high confidence (Stage A's job there was preliminary). Stage A wins for definitive blocks (`fail` + `severity: 'block'` + high confidence) — the LLM doesn't get to override hard structural failures.
>   - Overall verdict: any final gate `verdict: 'fail'` ⇒ `needs-clarification`; otherwise `admit`.

### Additional Occurrences

**Configuration** (`.ai-sdlc/dor-config.yaml`):
> kind: DorConfig
> rubricVersion: v1
> evaluationMode: enforce  # flipped from warn-only on 2026-05-03

**Refinement-reviewer agent** (`agents/refinement-reviewer.md`): the Stage B LLM evaluator with the 7 gates as binary yes/no questions.

**Execute Step 1 gate** (`commands/execute.md` line 180):
> If `Needs Clarification` (RFC-0011 §7.3 + Phase 4 / AISDLC-115.5), refuse — the Definition-of-Ready gate flagged the task as not yet executable. Print the refusal message naming the blocked gates and point the operator at the DoR clarification thread … Do NOT bypass — the Definition-of-Ready gate is the contract that issues entering execution have been judged actionable.

**Auto-pass rules** (`pipeline-cli/src/dor/auto-pass.ts`): pre-Stage-A bypass for trusted authors (dep bumps, automated PRs) — first-match-wins rule list.

**Calibration log** (`pipeline-cli/src/dor/calibration-log.ts`): records every DoR decision for the corpus aggregator.

## Pattern Description

Before any task can be dispatched, it must pass the Definition-of-Ready (DoR) gate, which evaluates the task body against **7 named gates**:

1. **Acceptance criteria binary-testable** (Stage A: have ACs; Stage B: are they testable?)
2. **No placeholder tokens** (Stage A: regex for TBD/TODO; Stage B: semantic placeholders)
3. **References resolve** (Stage A: link checks; Stage B: bare references that should be linked)
4. **Scope bounded** (Stage B only — one PR's worth)
5. **Specific affected surface** (Stage A: surface named; Stage B: surface specific enough)
6. **Done-state describable** (Stage B only — can a reviewer describe the end state?)
7. **No unstated dependencies** (Stage A: structural; Stage B: invisible deps)

The gate has **two evaluation stages**:

- **Stage A** (deterministic, <100ms, free): regex / link checks / structural inspection. Implemented in pure TypeScript (`pipeline-cli/src/dor/evaluate.ts`).
- **Stage B** (LLM call): only invoked for gates Stage A couldn't decide (`verdict: skip` or `confidence < high`). Delegated to the `refinement-reviewer` subagent.

The composite evaluator merges per-gate verdicts:
- Stage B wins for the gates it owns (4, 6) and for low-confidence Stage A passes
- Stage A wins for definitive structural blocks ("fail + severity: block + confidence: high") — the LLM cannot override a hard structural failure

Overall verdict: any `fail` gate ⇒ `needs-clarification`; otherwise `admit`. With `evaluationMode: enforce`, `needs-clarification` refuses dispatch.

## Underlying Theory

The framework's organizing argument from `VISION.md`: **"AI decisions made under uncertainty mid-execution are expensive and often wrong."** The Definition-of-Ready gate is the mechanism that frontloads decisions before dispatch, so the agent executes a pre-resolved contract rather than navigating ambiguity mid-run.

Two convergent pressures:

1. **Cost-asymmetry**: a clarification question asked before dispatch costs the operator one round-trip. A clarification question asked mid-execution costs the operator's attention + the spent LLM tokens + the recovery cost. The DoR gate is structured to make pre-dispatch clarification dramatically cheaper than mid-execution recovery.

2. **Agent autonomy boundary**: the framework wants the agent to be autonomous *given a well-framed contract*. The DoR gate is the boundary where the operator's decisions end and the agent's execution begins. Refusing dispatch on `needs-clarification` keeps the boundary sharp.

The two-stage split (Stage A free, Stage B LLM call) is the cost-bounded implementation: most well-formed issues pass Stage A and only well-formed-but-uncertain issues incur the Stage B LLM call. Obviously broken issues fail Stage A and skip Stage B entirely.

## Mechanism

### Structure

```
IssueInput → Auto-pass rules (first-match-wins)
            │
            ├── matched → skip gates in rule's set, mark as auto-passed
            └── no match → full evaluation

Stage A (deterministic, per gate):
  For each gate in {1..7}:
    Run deterministic check
    Output: {verdict, severity, confidence, finding}
    Definitive blocks (fail + block + high) → terminal

Stage B (LLM, conditional):
  Pick gates needing Stage B (STAGE_B_OWNED + low-confidence Stage A passes)
  Single composite prompt to refinement-reviewer
  Returns per-gate {verdict, confidence, finding}

Composite merge:
  Per-gate: Stage B wins where it ran, Stage A wins for definitive blocks
  Aggregate confidence: floor across gates (any low → low, etc.)
  Overall: any fail → needs-clarification; else → admit

Persist:
  Calibration log entry (for corpus aggregator)
  DoR comment on issue/PR (idempotent marker)

If verdict = needs-clarification AND evaluationMode = enforce:
  /ai-sdlc execute refuses dispatch
  Operator addresses questions → /ai-sdlc dor-recheck → re-evaluate
```

### Enforcement

- `evaluationMode: enforce` in `.ai-sdlc/dor-config.yaml` is the operative switch (flipped 2026-05-03)
- Step 1 of `/ai-sdlc execute` refuses to proceed when task status is `Needs Clarification`
- Stage A is implemented in deterministic TypeScript with hermetic tests
- Stage B's per-gate `low` confidence routes to human triager (RFC §5.5 / Q4)
- Auto-pass rules are first-match-wins with explicit `gatesSkipped` / `gatesRetained` sets
- The DoR comment uses an idempotent `<!-- ai-sdlc:dor-comment -->` marker so re-evaluation updates the same comment
- Calibration log feeds the corpus aggregator for continuous re-calibration

### Variations

- **Auto-pass** (dep bumps, trusted automated PRs): bypass all gates via first-match-wins rule
- **Partial Stage B** (well-formed issues): only gates 4 + 6 need Stage B
- **Full Stage B** (low-confidence Stage A): more gates escalate to Stage B
- **Shadow mode** (legacy): `evaluationMode: warn-only` runs evaluation but does not block — superseded by enforce

## Cross-References

### Relies On Assumptions
- Issues can be evaluated against a small fixed gate set
- Cost-asymmetry: clarification before dispatch < clarification mid-execution
- Stage A's deterministic checks correctly identify hard structural failures
- Stage B's LLM judgments are reliable for semantic gates (4, 6) and low-confidence escalations

### Protected By Interceptions
- `evaluationMode: enforce` prevents bypass
- Schema validation on `dor-config.yaml` catches malformed configurations
- Calibration log is append-only; tampering would surface in CI's `is-docs-only-changeset` check
- The Stage A wins-for-definitive-blocks rule prevents LLM override of structural failures

### Composes With Patterns
- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` (DoR is the canonical instance)
- `ai-sdlc--organizational--admission-filter-chain` (DoR-readiness is filter 6 of 8)
- `ai-sdlc--organizational--idempotent-comment-marker-upsert`
- `ai-sdlc--organizational--review-calibration-corpus`

### Instances Across Frameworks
- **OpenSpec** has a similar admission gate via CLI-JSON
- **PRD-Taskmaster** has preflight checks but not a 7-gate semantic evaluator
- **Spec Kit** has a constitution-as-cascade-anchor that plays a similar gating role
- **BMAD** has DoR-like sprint readiness, less formal
- AI-SDLC's two-stage gate (deterministic + LLM with merge rules) is the most structured admission gate in the analyzed KB

### Theory Linkage
Serves **specification-theory** (formal-translation side): the DoR gate is the framework's mechanism for translating human intent into agent-executable contracts. Also serves **autonomy-theory** (graduated-autonomy): the agent earns dispatch by passing the gate; uncertainty surfaces back to the operator pre-dispatch.

## Economic Attributes
- **Cost Tier**: low to medium (Stage A free; Stage B one LLM call when invoked)
- **When to Skip**: auto-pass rules bypass for trusted automated PRs (dep bumps, etc.)
- **Tradeoff**: gains pre-dispatch contract resolution at the cost of operator clarification round-trips for ambiguous issues
