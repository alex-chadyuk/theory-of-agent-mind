# Synthesis Review: OpenSpec (@fission-ai/openspec 1.3.1)

**Reviewer role**: synthesis-reviewer (see `agents/synthesis-reviewer.md`)  
**Date**: 2026-05-07  
**Inputs**: `knowledge-base/frameworks/open-spec.md`; KB entries `open-spec--*` (29 assumptions, 28 patterns, 36 interceptions before this review); verified sources under `OpenSpec/` as cited below.

---

## Coverage score

**Estimated 82–88%** of *agent-facing* and *schema-contract* material that Phase 3 targets is reflected in the corpus.

**Strong coverage**: All eleven workflow templates under `src/core/templates/workflows/*.ts`, `schemas/spec-driven/schema.yaml`, `instruction-loader.ts` (instruction JSON contract), dogfood `openspec/config.yaml`, and `README.md` philosophy / usage notes are well represented. The framework report is unusually deep on structure, instruction priority, and negative space (legacy cleanup, empty `AGENTS.md`, parallel-merge risk).

**Systematic under-coverage**: **Organizational patterns** — before supplemental entries, **zero** `open-spec--` entries used `Domain: organizational` despite the DAG, bulk-archive multi-change flow, and schema-driven narrowing being central. Several **taxonomy subcategories** under `agent-capability` and `llm-behavior` have no dedicated assumption (see checklist). **Theories** pillar: no `open-spec--` theory entries (out of scope for this phase unless requested).

**Reasonable scope limits**: Full enumeration of 27 tool adapters, every Vitest file, and all `openspec/specs/*.md` capability prose was not expected for Phase 3; the report calls out adapter variance and self-host specs as triangulation.

---

## Completeness checklist

### Assumptions — by taxonomy subcategory

| Pillar | Subcategory | Covered? | Representative entry or note |
|--------|-------------|----------|------------------------------|
| **agent-capability** | tool-use | Yes | `agents-can-run-cli-and-parse-json` |
| | context-management | Partial | Implied by README context-hygiene + `user-must-defend-against-context-rot` (llm-behavior); no dedicated agent-capability/context-management entry |
| | reasoning-depth | Yes | `agents-can-perform-intelligent-spec-merging`, conflict resolution, onboard pedagogy |
| | code-comprehension | Partial | Spread across explore/verify/sync; no single subcategory-tagged entry |
| | state-persistence | Yes | `filesystem-existence-as-state-machine` |
| | orchestration | Yes | `subagent-handoff-is-host-tool-capability` |
| | cost-sensitivity | Gap (genuine) | Framework recommends high-tier models (README) but does not encode model **tiering** inside the CLI; economic patterns capture *recommendation cost*, not agent-capability/cost-sensitivity |
| | platform-capability | Yes | `agent-agnostic-uniform-skill-corpus`; host shell dependence is cross-linked from CLI assumption |
| **llm-behavior** | instruction-fidelity | Partial | Anti-mirror / CLI authority touch this; no `instruction-fidelity`-labeled entry |
| | prompt-sensitivity | Gap (mostly absent) | Little evidence of ordering/phrasing experiments; **genuinely thin** in source |
| | failure-modes | Yes | Fabrication, auto-select, drift-to-implement, non-idempotency |
| | reasoning-patterns | Partial | Pedagogy and audit patterns exist as **patterns**, not llm-behavior subcategory tags |
| | model-specificity | Yes | `high-reasoning-models-required` |
| | self-awareness | Gap (absent) | No substantial “monitor own reasoning” prompt layer beyond verify heuristics |
| | compliance-psychology | Gap (thin) | Mostly **structure** (CLI, Zod) vs persuasion; **genuinely weaker** than e.g. Superpowers |
| | degradation-profile | Partial | Context rot pushed to **user**; one clear degradation assumption |
| **user-interaction** | technical-sophistication | Yes | `solo-developer-or-small-team`, lighter ceremony |
| | input-structure | Partial | Kebab-case / describe change — scattered |
| | trust-model | Yes | Feedback approval, user as selector |
| | review-engagement | Partial | Checkbox/tasks truth — overlaps development-workflow |
| **development-workflow** | process-model | Yes | actions-not-phase-gates, brownfield, checkbox SoT |
| | quality-gates | Yes | Asymmetric rigor (schema strict / archive warn-not-block) |
| | collaboration-model | Yes | Solo/small team |
| | toolchain | Yes | Git/folder conventions |
| **threat-model** | agent-adversarial | Yes | `agent-presumption-is-primary-threat` |
| | external-adversarial | Yes | `external-adversaries-out-of-scope` |
| | environment-adversarial | **Gap (was)** | CLI/install/disk/parse — **supplemental assumption added** |
| | cascade-model | **Gap (was)** | Replace-only parallel archive Silent data loss — **supplemental assumption added**; merge plan explicitly documents |

### Patterns — domain × type mapping

**Cognitive** (taxonomy lists 9 types): present in corpus — `decomposition` (three-dimension audit), `sequential-reasoning` (onboard EXPLAIN→…), `analogical-reasoning` (header-as-identifier, conflict-resolution — *classification debatable*), `metacognition` (stance-not-workflow), `perspective-taking` (behavior-first), `uncertainty-handling` (calibrated severity, cli-mediated ground truth), `goal-reasoning` (topological order), **missing before supplement**: `resource-estimation` (**added**), `self-interrogation` (no dedicated entry — **gap**, mostly absent in prompts).

**Behavioral** (8 types): `read-before-write`, `incremental-delivery`, `escalation`, `verify-before-claim`, `context-hygiene` covered; **missing**: `test-first` (not OpenSpec’s core), `recovery` (only as pause-list overlap with escalation), `commit-discipline` (not emphasized).

**Organizational** (8 types): **before supplement — none.** **Added**: `artifact-cascade`, `pipeline` (DAG / topological workflow), `fan-out-fan-in` (bulk-archive selection), `parallel-safety` (capabilities + documented merge gap). Still **missing** as first-class pattern entries: `review-gate` (warn-not-archive is closer to anti-gate), `iterative-refinement` (implicit in fluid integration), `context-injection` (strong as interception + loader; could be pattern), `knowledge-accumulation` (specs as persistent knowledge — partially in framework report only).

**Economic** (3 types): **all three** present (`cost-quality-tradeoff`, `effort-allocation`, `automation-boundary`-related asymmetric rigor / non-blocking verify).

### Interceptions — by type

| Type | Count (before → after supplement) | Notes |
|------|-------------------------------------|--------|
| thought | 7 | Includes mirror, crystallization, stance, calibrated severity |
| behavioral-guardrail | 11 | NEVER / MUST / STOP cluster |
| priority-override | 5 | CLI JSON, schema pin, user selection, verify vs archive |
| attention-director | 5 | Status JSON, instructions JSON, contextFiles, continuity doc |
| failure-mode-countermeasure | 7 → 8 | + parallel archive / no merge UX (documented structural gap) |
| security-countermeasure | 3 | Telemetry field restriction, CI auto-disable, context size cap |

**thought**: six taxonomy types are listed for interceptions; **all six** have at least one entry. `security-countermeasure` set is **narrow** (telemetry + config size); **no** prompt-injection scanner or path-traversal validator in CLI — consistent with `external-adversaries-out-of-scope`.

---

## Gaps found (files / lines)

1. **`open-spec--` organizational patterns**: No entries until this review pass — DAG + narrowing + multi-change archive are first-class in `schema.yaml`, `graph.ts`, `bulk-archive-change.ts`, `openspec-parallel-merge-plan.md`.
2. **`docs/concepts.md`**: Workspace “not ready” warning (cited in framework report) — not distilled into a dedicated assumption/interception (acceptable if workspace treated as non-shipped).
3. **`src/core/archive.ts`**: Replace-only merge mechanics — only indirectly covered via framework report + merge plan; **cascade assumption** added.
4. **Theory pillar**: Empty for OpenSpec (optional follow-up).
5. **`self-interrogation` cognitive pattern**: No strong source — **gap accepted as absent**.

---

## Accuracy issues (misquotes / line refs)

1. **`open-spec--priority-override--cli-json-as-source-of-truth.md`**: Cited `docs/opsx.md` with a **fabricated paraphrase** as if it were a quote (“Use contextFiles…”). **Fixed**: Section now cites `docs/opsx.md` lines **461–508** with an excerpt from the real **Information Flow** block and clarifies that the `contextFiles` sentence lives in `apply-change.ts` (lines **150**, **307**). **Verified**.
2. **`open-spec--security-countermeasure--context-size-cap-50kb.md`**: Described **50,000 characters** and **hard load failure**. Actual implementation uses **UTF-8 bytes** (`50 * 1024`) and **warn + ignore context** (`project-config.ts` lines **101–110**). **Fixed** (including Effectiveness / Potential Weaknesses prose).
3. **Resource-estimation pattern (initial draft)**: First revision overstated “fails read” for oversize context; aligned to **warn + drop `context` only** before publication.

### Supporting spot checks (passed)

- **`schema.yaml` / README / explore / onboard / `WORKSPACE_REIMPLEMENTATION_DIRECTION.md`**: CRITICAL 4-hashtag rule (lines 50–52), README philosophy (lines 27–33) + usage notes (160–162), explore IMPORTANT block (lines 15–17) + Guardrails (282–289 skill; 460–467 command), onboard Guardrails (555–563), Implementation Discipline (418–442) — **match**.
- **`instruction-loader.ts`**: `formatChangeStatus` at **322–368**; `generateInstructions` **216–280** (JSDoc injection order **205–208**) — KB references to 322–368 and 202–280 are **acceptable** (end of `loadChangeContext` ends 200; comment block starts 202).
- **`new-change.ts`**: Guardrails at **70–72** — **match** agent-presumption cite.
- **`continue-change.ts`**: “STOP after creating ONE artifact” at **73**; anti-auto-select at **31** — **match**.

**Minor classification (not “wrong quote”)**: `open-spec--cognitive--header-as-identifier-reasoning.md` uses **Pattern Type: analogical-reasoning**; the mechanism is closer to **structured decomposition / identifier discipline**. Optional relabel only.

---

## Contradictions

1. **Auto-select vs always-ask**: `apply-change.ts` allows **auto-select when exactly one active change** (`open-spec--priority-override--user-selection-authority` acknowledges this). Selection skills forbid guessing when **ambiguous**. **Not a documentation error** — calibrated rule. Ensure future synthesis states **“singular default / plural ask”** explicitly end-to-end.
2. **Fluidity vs strict grammar**: Philosophy says “fluid not rigid”; schema + validator require **strict** markdown (4 hashtags, delta headers). Framed as hybrid in framework report; **no contradiction** if read as “process fluid, format strict.”

---

## Missing insights (high value)

1. **Cascade / blast radius**: `openspec-parallel-merge-plan.md` is explicit that **archiving is replace-only** and **silent sibling scenario loss** is possible — deserves a **threat-model / cascade** assumption (added).
2. **Organizational pattern layer**: Artifact narrowing (proposal → specs → design → tasks) is the **artifact-cascade** archetype; previously only implied.
3. **Resource estimation**: `MAX_CONTEXT_SIZE = 50 * 1024` in `project-config.ts` is a concrete **context budget** cap — fits **cognitive/resource-estimation** (added).
4. **Environment-adversarial**: Failure modes include **no `openspec` on PATH**, corrupt JSON, read-only FS — user/operator-owned; little in-framework mitigation (added as assumption).

---

## Commendations

1. **Framework report** (`open-spec.md`): Exemplary inventory, instruction-priority analysis, and honesty about parallel-merge risk and empty `AGENTS.md`.
2. **Interception depth**: Strong clustering of NEVER/STOP guardrails with carve-outs (explore MAY write artifacts).
3. **Security-countermeasure trio**: Telemetry restriction + CI disable + **50KB context cap** are well grounded in code (not hand-waving).
4. **Primary-source discipline**: Most entries cite `workflows/*.ts` and `schema.yaml` with verifiable quotes.

---

## Verdict

**PASS WITH NOTES**

**Rationale**: High analytical quality and verified quotations on spot-check; `cli-json-as-source-of-truth` and `context-size-cap-50kb` were corrected against source. The main systematic gap was **organizational pattern coverage** and **explicit cascade/environment threat-model entries**, addressed within the **12-entry supplemental budget** (8 new KB files + 2 surgical fixes to existing interceptions).

**Supplemental integration** (this iteration):

- New assumptions: `open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md`, `open-spec--threat-model--environment-failures-are-operator-owned.md`
- New patterns (organizational + cognitive): `open-spec--organizational--artifact-cascade-spec-driven-narrowing.md`, `open-spec--organizational--pipeline-dag-topological-order.md`, `open-spec--organizational--fan-out-fan-in-bulk-archive.md`, `open-spec--organizational--parallel-safety-and-merge-plan-gap.md`, `open-spec--cognitive--resource-estimation-context-cap-cli-budget.md`
- New interception: `open-spec--failure-mode-countermeasure--parallel-delta-no-conflict-ux-structural-gap.md`

---

## Post-review integration note (2026-05-07)

Phase **3.5** produced seven `theories/open-spec--*` entries after this review text was written; **`INDEX.md`** lists them under each theory heading. Evidence links inside those theory files use `../assumptions/…`, `../patterns/…`, etc., so paths resolve from `theories/`.

---

## Changelog (this review)

| Action | Item |
|--------|------|
| Fix | `interceptions/open-spec--priority-override--cli-json-as-source-of-truth.md` — `docs/opsx.md` citation |
| Fix | `interceptions/open-spec--security-countermeasure--context-size-cap-50kb.md` — byte cap + warn-and-ignore |
| Add | 8 KB entries (2 assumptions, 4 organizational patterns, 1 cognitive pattern, 1 failure-mode interception) |
