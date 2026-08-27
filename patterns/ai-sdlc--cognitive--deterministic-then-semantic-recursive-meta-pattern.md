# Pattern: Deterministic-Then-Semantic, Recursively Applied (Meta-Pattern)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: decomposition (applied *recursively* across every cognitive evaluation surface in the framework)
- **Rigidity**: mandatory (named as the framework's *signature* design shape — every evaluation surface implements it)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source

The shape — "deterministic check first, semantic AI second" — is named and applied at **six distinct surfaces** of the framework, and at most of them it is implemented in a structurally identical way: a TypeScript / shell deterministic stage produces a verdict; only the residue routes to an LLM (or human) for semantic judgment.

#### Surface 1 — Definition of Ready (DoR)

- **File**: `pipeline-cli/src/dor/stage-b.ts`
- **Lines**: 1-40
- **Quote**:
> Stage B — LLM-backed semantic evaluator.
> RFC-0011 Phase 2b (AISDLC-115.3). Stage B owns the gates that need semantic judgment Stage A can't make on its own.

Reinforced in `ai-sdlc-plugin/agents/refinement-reviewer.md` (lines 25-41):
> Stage A (deterministic) owns gates 2 (no markers), 3 (refs resolve), and the structural side of gates 1 / 5 / 7.
> Stage B (you) owns gates 4 (scope bounded) and 6 (done-state describable) entirely.
> Stage A is fast (<100ms) and free; Stage B is the LLM call.

#### Surface 2 — Reviewer epistemology (Deterministic-First principle)

- **File**: `.ai-sdlc/review-principles.md`
- **Lines**: 12-16
- **Quote**:
> ## 2. Deterministic-First
>
> If a linter, type checker, test suite, or CI check can catch it, don't report it.
> CI is authoritative for: lint, format, types, test failures, coverage, schemas.
> See the CI Boundary table for the complete list.

The LLM reviewer is structurally *second* — CI is the deterministic first pass; the LLM only covers the residue (semantic concerns CI cannot evaluate).

#### Surface 3 — Cascade verification

The DSSE attestation pipeline runs **schema validation first** (`schemas/orchestrator-failure-patterns.v1.schema.json` against the YAML — orchestrator refuses to start on schema violation), and only THEN runs the semantic playbook handlers. Structural validity is gate one; semantic dispatch is gate two.

- **File**: `.ai-sdlc/orchestrator-failure-patterns.yaml`
- **Lines**: 9-19
- **Quote**:
> Validated against `.ai-sdlc/schemas/orchestrator-failure-patterns.v1.schema.json` at orchestrator startup — schema-violation = orchestrator refuses to start.
> …
> IMPORTANT: keys must be exactly `mode`, `budget`, `escalateImmediately`, `description`. Unknown keys are a hard validation failure (Q9 strict).

#### Surface 4 — Rebase conflict resolution

- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`
- **Lines**: 18-32
- **Quote**:
> Your job is to rebase a PR's worktree onto the latest `origin/main`, resolve the mechanical 80% of conflicts that don't need human judgment, and escalate the architectural 20% that do.

Mechanical-first (the 5 enumerated rules: CHANGELOG, test additions, non-overlapping code, prettier drift, push policy); semantic-second (the 4 escalation cases). The *human* is the semantic gate at this surface — the LLM doesn't get to guess intent.

#### Surface 5 — Triage scoring

- **File**: `pipeline-cli/src/triage/` (composite formula: `SA × D-π × ER × (1 + HC)`)
- Cross-reference: `commands/triage.md`
- **Quote** (from `commands/triage.md`):
> The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance.

Deterministic composite scoring (TypeScript, multi-layer: deterministic scoring + structural eligibility + LLM-presented narrative); the LLM is the *presenter*, not the *decider*.

#### Surface 6 — Pipeline gates / attestation signing

- **File**: `.husky/pre-push`
- **Lines**: 1-32
- **Quote** (full chain):
> 1. Coverage gate — fails fast on under-tested code so we don't sign an attestation for a build we'd reject anyway.
> 2. Auto-close backlog task (AISDLC-220) — mechanical detection of `(AISDLC-N)` in commit subjects.
> 3. Auto-sign attestation (AISDLC-133) — mechanical envelope generation.

Gate scripts (mechanical) run BEFORE the LLM signs the attestation. The signature is the deterministic output of the deterministic gates.

### Additional Occurrences

- **PR classifier** (`commands/execute.md` lines 361-388): Step 7a `cli-classify-pr` is a deterministic ruleset; only on `confidence < 0.7` does it fall open to spawn all three reviewers (i.e., escalate to the semantic LLM judgment).
- **Incremental review gate** (Step 7a-bis): `cli-incremental-decide` runs a deterministic content-hash check; only the diff-against-prior-marker case routes to the LLM.
- **Admission filter chain** (`pipeline-cli/src/orchestrator/admission/`): `DependencyReadiness` → `Dispatchability` → `DorReadiness` — deterministic structural filters before the DoR gate (which itself is Stage A → Stage B).
- **Pipeline cascade** generally — every Step 0–13 has a deterministic precondition check before the LLM-driven body.

## Pattern Description

The "deterministic check first, semantic AI second" shape is **applied recursively** across the framework. Every cognitive evaluation surface implements it; many surfaces have it *nested* — a deterministic-first/semantic-second structure embedded inside another deterministic-first/semantic-second structure.

This is the framework's **signature design shape**. It is the "fractal" form of `ai-sdlc--cognitive--mechanical-to-hook-never-llm` — the heuristic applied not just once at the top of each pipeline, but recursively at every level of decomposition.

Concretely, the recursive layering looks like:

```
Pipeline Step (e.g., review)
│
├── deterministic precondition (CLI exit code check)        ← outer determinism
│
└── if precondition passes:
    │
    ├── deterministic dispatch (cli-classify-pr)            ← middle determinism
    │
    └── if dispatch says "spawn":
        │
        ├── deterministic content-hash incremental check    ← inner determinism
        │   (cli-incremental-decide)
        │
        └── if hash differs:
            │
            ├── deterministic Stage A check                 ← innermost determinism
            │   (regex / structural for review-relevant gates)
            │
            └── LLM reviewer call (Stage B)                 ← only here
```

The LLM is reached *only* when **all** the upstream deterministic stages have either passed-with-uncertainty or routed-to-semantic-judgment. The same shape appears, recursively, inside each LLM-driven subagent: the rebase-resolver applies 5 mechanical rules before escalating; the developer subagent runs deterministic verification (`pnpm build && pnpm test && pnpm lint && pnpm format:check`) before commit.

## Underlying Theory

The framework's belief is that **deterministic-then-semantic is not a one-shot pattern but a *generative* pattern** — applying the same shape recursively produces a maximally cost-efficient and maximally auditable cognitive pipeline.

Three structural payoffs justify the recursion:

1. **Cost monotonicity**: each layer of determinism that fires saves the LLM call below it. Stacking layers compounds the savings.
2. **Failure-domain narrowing**: each deterministic layer that passes narrows the residue the LLM must consider, so the LLM call (when it happens) is on a smaller, sharper question.
3. **Override-resistance compounds**: every deterministic layer is one more place the LLM cannot rationalize past. The composite filter is stronger than any single layer.

The pattern is the **signature shape** of the framework. To understand AI-SDLC's architecture is to understand that this recursive shape is the unifying principle: take any cognitive surface, look for the deterministic-first/semantic-second split inside it, and you will find it.

## Mechanism

### Structure (recursive)

```
At every level of the framework's decomposition:

  cognitive_eval(input):
    deterministic_check = stage_A(input)
    if deterministic_check.is_definitive:
      return deterministic_check.verdict           ← LLM never invoked

    semantic_input = deterministic_check.residue
    if recursable(semantic_input):
      return cognitive_eval(semantic_input)        ← recurse: deterministic-first again

    return llm_call(semantic_input)                ← only the residue reaches here
```

At any level, the LLM call is preceded by one or more deterministic gates. The deeper into the framework one looks, the more levels of determinism are stacked above the LLM.

### Enforcement

- Each deterministic stage is implemented in **pure TypeScript** (no LLM): `pipeline-cli/src/dor/evaluate.ts`, `pipeline-cli/src/cli/classify-pr.ts`, `pipeline-cli/src/cli/incremental-decide.ts`, `pipeline-cli/src/triage/admit.ts`, etc.
- Each LLM stage is invoked via the **`SubagentSpawner` injection point**, so the LLM boundary is explicit and the deterministic stack above it is structurally distinct.
- The DoR `composite.ts` merger has an explicit rule: "Stage A wins for definitive blocks — the LLM doesn't get to override hard structural failures." The semantic stage is **subordinate** to the deterministic stage at every level.
- Review Principle 2 (Deterministic-First) makes the recursive shape **part of the reviewer's mandate** — a reviewer should not report anything CI could catch.
- The pattern is **self-replicating** by code review: when a new cognitive surface is added, the reviewer asks "where is the Stage A?" — the recursion is enforced socially as well as structurally.

### Variations

| Surface | Stage A (deterministic) | Stage B (LLM or human) |
|---------|-------------------------|------------------------|
| DoR | 7 gates (regex/links) | refinement-reviewer LLM |
| Reviewer epistemology | CI checks (lint/types/tests/coverage) | code-reviewer / security-reviewer / test-reviewer |
| Cascade verification | Schema validation | Playbook handler dispatch |
| Rebase | 5 mechanical rules | Operator (human escalation) |
| Triage | Composite scoring formula | Triage LLM (presenter only) |
| Pipeline gates | Pre-push hook chain | Attestation signature |
| PR classifier | `cli-classify-pr` rules | Fall-open to all reviewers |
| Incremental review | Content-hash check | Reviewer spawn if differs |
| Admission chain | DependencyReadiness + Dispatchability + DorReadiness filters | DoR Stage B LLM if all pass |

The variations differ in *what the Stage B is* (LLM, human, all-reviewers fall-open) but not in the *shape* — deterministic-first/semantic-second is invariant.

## Cross-References

### Relies On Assumptions
- `ai-sdlc--agent-capability--deterministic-pipeline-is-cheaper-than-llm-judgment` — the cost-asymmetry premise
- `ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty` — uncertainty grows with the size of the input the LLM must consider; deterministic-first narrows it
- `ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail` — the LLM-as-override risk that recursive deterministic-first prevents

### Protected By Interceptions
- `ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction` — the LLM cannot override the deterministic verdict above it
- `ai-sdlc--security-countermeasure--ci-skip-marker-gate` — protects the deterministic CI substrate that the Deterministic-First reviewer principle relies on

### Composes With Patterns

This pattern is the **recursive form** of two existing entries:

- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` — the *local* instance of the shape at a single surface (DoR, classifier, etc.). This entry generalizes it to the **recursive meta-pattern** observed across surfaces.
- `ai-sdlc--cognitive--mechanical-to-hook-never-llm` — the design *heuristic* that produces the shape. This entry is the *output*: applying the heuristic recursively yields the fractal architecture.

Other related entries (each is a *local* instance):

- `ai-sdlc--cognitive--cli-does-math-llm-presents` — Stage A is the CLI scoring; Stage B is the LLM presenter
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` — the rebase-surface instance
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` — Principle 1 + Principle 2 together implement the recursive shape at the reviewer surface
- `ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first` — DoR-specific cost framing
- `ai-sdlc--organizational--admission-filter-chain` — chain of deterministic filters before the DoR Stage B LLM call
- `ai-sdlc--organizational--step-contracts-as-typed-functions` — the TypeScript contract substrate that makes each deterministic stage testable

### Instances Across Frameworks
- **PRD-Taskmaster** has `prd-taskmaster--organizational--tool-routing-by-determinism` — operation-level routing, but not the recursive depth AI-SDLC achieves.
- **OpenSpec** uses CLI-JSON for similar deterministic-first dispatch but the recursion is shallower (typically one level).
- **Spec Kit** has hooks (deterministic) and slash commands (LLM) but lacks the multi-level cognitive nesting.
- **BMAD** uses sprint-based isolation; orthogonal axis.

AI-SDLC's distinguishing feature is the **recursive application** — the shape is not just one-shot at the top of the pipeline but repeated at every level of decomposition.

### Theory Linkage
This pattern is the structural form of **autonomy-theory** (graduated autonomy): LLM autonomy is granted ONLY over the residue every level of determinism above failed to resolve. It is also the form of **error-theory** (architectural side): errors are caught at the cheapest, most-deterministic level capable of catching them, so the LLM never operates on a question a deterministic check could have settled. It composes with **quality-theory** (process-correct via stacked deterministic stages) and **economic-theory** (cost ceiling per evaluation). The recursion is plausibly the framework's most-load-bearing single design observation — most of the architecture is an instance of it.

## Economic Attributes
- **Cost Tier**: Stage A layers = near-free (TypeScript/shell, milliseconds); Stage B = medium (LLM call); each Stage A layer that fires saves the Stage B below it, so total cost is monotonically lower than a flat-LLM design.
- **When to Skip**: never — the pattern is the framework's signature shape, not optional. New cognitive surfaces are expected to implement it.
- **Tradeoff**: gains a sharp cost ceiling + structural override-resistance + auditability at every level, at the cost of substantial engineering investment in the deterministic stages (every Stage A is real code with real tests). Mitigated by the fact that the deterministic stages compose — DoR Stage A reuses link-resolution, admission filters reuse readiness checks, etc.
