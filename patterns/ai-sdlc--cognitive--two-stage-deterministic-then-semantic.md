# Pattern: Two-Stage Deterministic-Then-Semantic Evaluation

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: decomposition (with resource-estimation component)
- **Rigidity**: mandatory (for DoR; emergent elsewhere)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/dor/stage-b.ts
- **Lines**: 1-40
- **Quote**:
> Stage B — LLM-backed semantic evaluator.
>
> RFC-0011 Phase 2b (AISDLC-115.3). Stage B owns the gates that need semantic judgment Stage A can't make on its own:
>   - Gates 4 (scope bounded) and 6 (done-state describable) ALWAYS return `verdict: 'skip'` from Stage A — Stage B is the sole owner of their final verdict.
>   - Gates 1, 5 (and optionally others) escalate to Stage B when their deterministic check passes with `confidence < high` (e.g. gate 1 has ACs but the LLM should judge whether they read as testable).

### Additional Occurrences

**Refinement-reviewer agent docstring** (`agents/refinement-reviewer.md` lines 25-41):
> RFC-0011 §4.4 splits the seven Definition-of-Ready gates into two buckets by what kind of judgment they need:
> - **Stage A (deterministic)** owns gates 2 (no markers), 3 (refs resolve), and the structural side of gates 1 / 5 / 7.
> - **Stage B (you)** owns gates 4 (scope bounded) and 6 (done-state describable) entirely — they need semantic judgment, not regex
>
> Stage A is fast (<100ms) and free; Stage B is the LLM call. The deterministic-first split keeps cost bounded — well-formed issues pass Stage A and only incur one Stage B call; obviously-broken issues fail at Stage A and skip Stage B entirely.

**Composite evaluator** (`pipeline-cli/src/dor/composite.ts` lines 17-35) — formalises the merge rules:
> - Per-gate winner: Stage B's verdict wins for every gate in `STAGE_B_OWNED_GATES` and for any gate Stage A passed with non-high confidence (Stage A's job there was preliminary). Stage A wins for definitive blocks (`fail` + `severity: 'block'` + high confidence) — the LLM doesn't get to override hard structural failures.

**PR classifier** (`commands/execute.md` lines 361-388): Step 7a `cli-classify-pr` runs a deterministic ruleset that decides WHICH reviewer subagents to spawn; only if the classifier "falls open" (confidence < 0.7) does the framework spawn all three.

**Incremental review gate** (Step 7a-bis): `cli-incremental-decide` runs a deterministic content-hash check that decides whether to skip reviewers entirely; only the diff-against-prior-marker case routes to the LLM.

**Triage** (`commands/triage.md`): "The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance."

## Pattern Description

The framework systematically structures any cognitive evaluation as: **(a) a deterministic Stage A** — regex, type checks, file lookups, schema validation, content-hash comparison, all running in TypeScript and producing structured verdicts in milliseconds — followed by **(b) an LLM-call Stage B** that only runs when Stage A returned `skip` (the question requires semantic judgment) or `confidence < high` (the deterministic answer is uncertain).

The pattern composes per-gate merge rules: Stage A wins for definitive structural blocks ("missing acceptance criteria") and Stage B wins for semantic gates ("are these ACs binary-testable?"). The merged verdict is what proceeds.

Surfaces where this pattern appears:

| Surface | Stage A (deterministic) | Stage B (LLM) |
|---------|-------------------------|---------------|
| Definition of Ready | 7 gates: structural / link / regex | 7 gates: semantic judgment by `refinement-reviewer` |
| PR reviewer selection | `cli-classify-pr` rules engine | Falls open to spawn all 3 reviewers if confidence < 0.7 |
| Incremental review skip | `cli-incremental-decide` content-hash | Spawns reviewers if hash differs |
| Triage admission scoring | `cli-admit` composite formula (`SA × D-π × ER × (1 + HC)`) | LLM presents the result with provenance |
| Rebase conflict resolution | Rule-1-to-4 mechanical patterns | Escalates to human, never LLM (escalation 1-4) |

## Underlying Theory

The framework's cost-asymmetry argument (`VISION.md`): **AI decisions made under uncertainty mid-execution are expensive and often wrong.** The corollary: deterministic decisions are cheap and reliable; LLM decisions are expensive and probabilistic. Therefore, structure every evaluation so the deterministic substrate carries as much load as possible, and reserve LLM calls for the residue that truly needs semantic judgment.

The pattern has two qualitative payoffs:

1. **Cost ceiling**: a single LLM call (Stage B) is the maximum spend per evaluation. Most evaluations spend $0 (Stage A passes high-confidence).
2. **Failure ceiling**: Stage A can definitively block (a missing AC blocks the issue) without invoking the LLM, so the LLM cannot override a structural fact. The LLM is asked yes/no semantic questions only — no opportunity to rationalise around hard constraints.

This pattern is the structural enforcement of `review-principles.md` principle 2 (Deterministic-First): "If a linter, type checker, test suite, or CI check can catch it, don't report it."

## Mechanism

### Structure

```
Input → Stage A (deterministic)
        ├── verdict: fail + severity: block + confidence: high
        │   → return FAIL (Stage B not called)
        ├── verdict: pass + confidence: high
        │   → return PASS (Stage B not called)
        └── verdict: skip OR confidence < high
            → Stage B called for this gate
              ├── LLM returns yes/no + confidence
              └── Merge: Stage B verdict wins for this gate

Aggregate per-gate verdicts → overall verdict + aggregate confidence
```

The confidence aggregate uses a floor: any `low` ⇒ `low` overall (escalate); else any `medium` ⇒ `medium` (act + spot-check); else `high`.

### Enforcement

- Stage A is implemented as pure TypeScript (no LLM) in `pipeline-cli/src/dor/evaluate.ts`, `pipeline-cli/src/cli/classify-pr.ts`, `pipeline-cli/src/cli/incremental-decide.ts`, etc.
- Stage B is invoked via the `SubagentSpawner` interface, so the LLM boundary is explicit and substitutable
- The `composite.ts` merger has an explicit rule: "Stage A wins for definitive blocks … the LLM doesn't get to override hard structural failures"
- Classifier fall-open is fail-safe: missing binary, unreadable input, or confidence < 0.7 returns `ALL_REVIEWERS` (no silently-skipped reviews)
- The two-stage shape is mirrored across many surfaces (DoR, classifier, incremental, triage, rebase) so the pattern is normative

### Variations

- **DoR**: two sequential stages, gate-level merge
- **PR classifier**: single deterministic call with fail-open semantics (Stage B implicit — if confidence low, spawn all reviewers as the "Stage B")
- **Incremental review gate**: deterministic skip-vs-delta-vs-full decision, with the LLM as the consumer of the chosen surface
- **Triage**: deterministic admission scoring with the LLM as the presenter, not the decider
- **Rebase**: deterministic mechanical rules with the human (not the LLM) as the Stage B escalation

## Cross-References

### Relies On Assumptions
- Deterministic checks are reliably cheaper than LLM calls (true for current API economics)
- The set of gates / questions / patterns admitting deterministic answers is enumerable in advance
- The Stage A residue (skip + low-confidence) is a small fraction of the total, so the LLM bill stays bounded
- Definitive structural failures should not be overridable by LLM reasoning

### Protected By Interceptions
- `validate-agent-output.ts` rejects Stage B returns that violate the schema, preventing prose-leak from corrupting the merge
- Fail-open classifier defaults (return ALL_REVIEWERS) ensure no silent skip on Stage A error
- `evaluationMode: enforce` (`.ai-sdlc/dor-config.yaml`) refuses dispatch on `needs-clarification` final verdicts

### Composes With Patterns
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` (Deterministic-First principle is its bedrock)
- `ai-sdlc--organizational--admission-filter-chain` (composes deterministic filters before LLM dispatch)
- `ai-sdlc--organizational--definition-of-ready-gate`
- `ai-sdlc--economic--llm-as-residue-only` (LLM only for what determinism cannot decide)

### Instances Across Frameworks
- **PRD-Taskmaster** `prd-taskmaster--organizational--tool-routing-by-determinism.md` — every operation is classified as deterministic-script-mediated or judgment-AI-mediated. AI-SDLC's pattern is broader (applies to evaluations, not just operations) and more formalised (per-gate verdicts with merge rules).
- **OpenSpec** uses CLI-JSON contracts for similar deterministic-first routing
- **Spec Kit** has a similar split between hooks (deterministic) and slash commands (LLM)

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy) and **error-theory** (architectural): the framework grants the LLM autonomy precisely on the residue that determinism cannot decide, and treats the determinism-LLM boundary as the structural defence against rationalisation. Also serves **quality-theory** (process-correct via deterministic stages).

## Economic Attributes
- **Cost Tier**: Stage A = low (free, <100ms); Stage B = medium (one LLM call per uncertain gate)
- **When to Skip**: never — pattern is mandatory at DoR and emergent elsewhere
- **Tradeoff**: gains a sharp cost ceiling and structural defence against LLM override at the cost of having to enumerate the Stage A ruleset (engineering investment)
