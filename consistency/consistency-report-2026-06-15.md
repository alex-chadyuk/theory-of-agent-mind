# Consistency Report — 2026-06-15

**Trigger**: Integration of ninth framework, **Ponytail v4.5.0** (`DietrichGebert/ponytail`) — 116 pillar entries (31 assumptions, 44 patterns [8 cognitive / 8 behavioral / 9 organizational / 19 economic], 34 interceptions, 7 theories) plus framework report and Phase-3 review.

**Scope**: Focused integration audit of Ponytail + KB-wide cheap orphan/reference scan.

**Verdict**: **Ponytail integration is CLEAN.** No within-Ponytail contradictions, no broken Ponytail references, full and exact INDEX coverage, full taxonomy compliance. The only broken references found anywhere in the KB are **4 pre-existing** dangling references among `open-spec`/`bmad`/`gsd` entries — unrelated to this integration (catalogued in §1 for hygiene).

---

## 1. Critical Issues (must fix)

### 1a. Within-Ponytail contradictions — NONE

The Phase-3 reviewer's soft "model-agnostic" tension is confirmed **resolved**. The two entries now read consistently:

- `patterns/ponytail--economic--no-model-tiering-absence.md` explicitly scopes its model-independence claim as **"tier-agnostic, NOT family-agnostic"** (line 20): *"the same gains hold WITHIN the Claude capability tier (Haiku/Sonnet/Opus) … the framework does not claim the gains transfer across vendors, and the llama3.2 non-transfer … marks the capability floor where they stop."* It cross-links directly to `[[ponytail--llm-behavior--tuned-and-benchmarked-on-claude]]`.
- `assumptions/ponytail--llm-behavior--tuned-and-benchmarked-on-claude.md` makes the family-specificity claim (behavior tuned on Claude, does not transfer down), and explicitly lists its own conflicts (the "works with 13 agents" breadth claim) as a *documented* tension rather than an unacknowledged one.

These are now two complementary facets of one coherent position (tier-independent *within* Claude; family-dependent *across* vendors), not a contradiction. **No fix required.**

A secondary sweep for other potential internal contradictions checked the most likely candidates:
- `economic--asymmetric-rigor-process-vs-suppression.md` ("near-zero process") vs `economic--self-qa-investment.md` ("high cost tier") — **not a contradiction**: both explicitly partition cost as *author/CI-borne* (high) vs *user-workflow-borne* (~zero). Consistent.
- `economic--cost-quality-inversion.md` ("no tradeoff") vs the various quality-floor entries — **not a contradiction**: the inversion is explicitly bounded to the over-building regime, with the "When NOT to be lazy" carve-out as the stated boundary marker.

**Result: zero within-Ponytail contradictions.**

### 1b. Broken references (Ponytail) — NONE

Programmatic scan of all 116 Ponytail entries: **zero** broken `[[wikilinks]]` and **zero** broken explicit `*.md` file references. All 14 spot-checked cross-framework instance references (ai-sdlc, bmad, spec-kit, prd-taskmaster, open-spec, claude-code targets) resolve to existing files.

### 1c. Broken references (pre-existing, NOT Ponytail) — 4, low priority

A KB-wide scan for explicit `*.md` file citations whose target file does not exist found **4 dangling references**, all predating this integration and all in `open-spec` entries (none touch Ponytail):

| Missing target | Cited in |
|---|---|
| `bmad--behavioral-guardrail--never-execute-menu-items-automatically.md` | `interceptions/open-spec--behavioral-guardrail--stop-after-step-5-new-change.md` |
| `gsd--threat-model--prompt-injection-defense.md` | `interceptions/open-spec--threat-model--external-adversaries-out-of-scope.md` |
| `open-spec--threat-model--known-data-loss-cascade-documented-not-mitigated.md` | `assumptions/open-spec--agent-capability--filesystem-existence-as-state-machine.md` |
| `open-spec--threat-model--user-content-protection-from-framework.md` | `interceptions/open-spec--threat-model--external-adversaries-out-of-scope.md` |

Notes for whoever fixes these (out of scope for this Ponytail audit, flagged for hygiene):
- `gsd--threat-model--prompt-injection-defense.md` is a **naming-variant bug**: the KB uses the prefix `get-shit-done--`, never `gsd--` (0 files use `gsd--`, 68 use `get-shit-done--`). The citing entry should point at the correct `get-shit-done--…` filename (verify the exact target exists; the threat-model name may also have changed).
- The two `open-spec--threat-model--…` targets and the `bmad--…never-execute-menu-items…` target appear to be renamed/never-created entries; the existing open-spec threat-model files are `agent-presumption-is-primary-threat`, `cascade-silent-scenario-loss-on-parallel-archive`, `environment-failures-are-operator-owned`, `external-adversaries-out-of-scope`. Re-point or remove the dead citations.

These do not block the Ponytail integration and were not introduced by it.

---

## 2. Cross-Framework Contradictions (EXPECTED — catalogued, NOT resolved)

These are the analytically valuable tensions Ponytail introduces against the eight prior (all SDLC/orchestration) frameworks. They are **assets for the eventual comparison report**, not errors. Ponytail is the KB's **first reduction/constraint framework** — the polar inverse of the eight expansion/structuring orchestrators — so it generates an unusually clean set of axis-level oppositions.

### CFC-1 — Cost⇄Quality: *inversion* vs *tradeoff dial* (the headline tension)
- **Ponytail**: `patterns/ponytail--economic--cost-quality-inversion.md` — for the over-building failure mode, cost and quality **co-move**; less code is simultaneously cheaper to generate, cheaper to own, AND not lower quality. There is *no Pareto frontier to slide along, only slack to cut.* The entry itself notes it is "Unique in the KB."
- **Opposed by**: BMAD ceremony levels (`bmad--economic--*` tiered rigor), Spec-Kit optional quality layers (`spec-kit--economic--uniform-model-allocation.md` + optional-layer patterns), PRD-Taskmaster autonomy ladder — all of which treat cost and quality as a **dial you trade along** (more process/tokens → more quality; less → more risk).
- **Why valuable**: This is the single deepest philosophical split in the KB. Every other framework's economic model assumes a tradeoff; Ponytail's central thesis denies it (within a bounded regime) and *publishes head-to-head LOC/USD/latency benchmarks to prove it* — the only framework that does so.

### CFC-2 — "No fast-path needed: the fast path IS the quality path" vs speed/quality tradeoff layers
- **Ponytail**: `patterns/ponytail--economic--cheapest-token-is-the-uncreated-one.md` + `never-written-code-zero-marginal-cost.md` — the minimal output is *also* the highest-quality output; there is no separate "quick mode" that sacrifices quality, because suppression improves both axes at once.
- **Opposed by**: frameworks with explicit speed/quality tiering — BMAD ceremony-level selection, Spec-Kit's optional/skippable layers, the general orchestrator stance that a "faster" path means a "lighter-process, lower-assurance" path.
- **Why valuable**: shows two opposite theories of where speed comes from — Ponytail: speed is a *byproduct of doing less*; orchestrators: speed is a *concession bought by lowering the process ceiling.*

### CFC-3 — Single-agent / no-orchestration vs the universal SDLC pipeline
- **Ponytail**: `patterns/ponytail--organizational--absence-of-orchestration-and-pipeline.md` — "the single most important organizational fact about ponytail." No pipeline, no fan-out/fan-in, no planner/worker split, no blocking review-gates on user code; the only "fan-out" is across 13 host *platforms*, not agents.
- **Opposed by**: essentially every prior framework's organizational core — ai-sdlc (`step-0-15-pipeline-decomposition`, `orchestrator-reconciliation-loop`, `pattern-c-worktree-isolation`, `merge-queue-rollup`), bmad (`step-file-sequential-reasoning`, `persona-based-role-specialization`), spec-kit (`sequential-execution-flow`), prd-taskmaster (`sequential-twelve-step-reasoning`).
- **Closest kin (NOT a contradiction)**: `open-spec--cognitive--stance-not-workflow-cognition.md` — Ponytail + open-spec are the KB's two "constraint/stance, not pipeline" frameworks. Worth pairing in the comparison report as the minority position.

### CFC-4 — "Process is overhead / YAGNI applied to the framework itself" vs "process is quality"
- **Ponytail**: `patterns/ponytail--economic--asymmetric-rigor-process-vs-suppression.md` + the autonomy/novelty theories (`autonomy-theory--graduated-by-economizing-aggressiveness-not-risk.md`, `novelty-theory--one-ladder-for-everything-yagni-consistent.md`) — spends ~zero on user-workflow process and concentrates all rigor on the suppression *instruction* and on self-QA of its own ruleset; building an orchestrator would *violate its own ladder*.
- **Opposed by**: the orchestrators' foundational premise that structured process (gates, phases, DoR/DoD, review stages) is the mechanism that *produces* quality — most sharply ai-sdlc's admission-filter-chain + merge-queue, and bmad's persona/step-file ceremony.
- **Why valuable**: the cleanest statement of the two opposing theories of quality assurance in the KB — quality-by-suppression (trust a strong model + cut waste) vs quality-by-process (scaffold the workflow so a fallible agent cannot skip steps). Note also Ponytail's autonomy theory grades autonomy by **economizing aggressiveness, not risk** — a different *axis* of graduation than every risk-graduated orchestrator, which is itself a comparison-report-worthy contrast.

> All four are **expected and retained as-is.** Do not reconcile. They are the payload for the cross-framework comparison report once ≥2 frameworks are in scope (now 9).

---

## 3. Merge Candidates / Cross-Framework Clusters

**No merge candidates.** No duplicate-named entries were found; all 116 Ponytail filenames are unique and distinct from prior frameworks. The following are **cross-framework clusters** (multiple frameworks occupying the same conceptual cell) — these are *comparison assets*, explicitly **NOT** merges:

### Cluster A — No-model-tiering (now a **4-framework cluster**)
`spec-kit` + `open-spec`(*) + `prd-taskmaster` + `ponytail` now all occupy the "no model tiering" cell, but for **distinct reasons** — keep all separate:
- `patterns/spec-kit--economic--uniform-model-allocation.md` and `patterns/prd-taskmaster--economic--uniform-model-allocation-absence.md` — absence because model choice is treated as *out of scope*; they lean on upstream spec/process quality.
- `patterns/ponytail--economic--no-model-tiering-absence.md` — absence for a *different* reason: it actively makes the chosen model cheaper via behavioral suppression and *measures* a model-independent cost win across Haiku/Sonnet/Opus. It is the only "no-tiering" framework that proves a model-independent saving.
- Opposed within the cluster by the *tiering* frameworks: `bmad--economic--model-tiering-cost-optimization.md`, `claude-code--economic--model-tiering-haiku-for-exploration.md`.
- **Action**: catalogue as a comparison-report cluster (absence-with-different-rationale + active-tiering on the other side). The Ponytail entry already documents this distinction in its "Instances Across Frameworks" section. (*) Confirm open-spec's membership when building the comparison entry; spec-kit/prd-taskmaster/ponytail are confirmed.

### Cluster B — Asymmetric rigor (4 frameworks, inverted direction for Ponytail)
`bmad--economic--asymmetric-validation-rigor.md`, `open-spec--economic--asymmetric-rigor-schema-over-process.md`, `claude-code--economic--asymmetric-rigor-in-git-operations.md`, and `ponytail--economic--asymmetric-rigor-process-vs-suppression.md` all occupy the "asymmetric rigor" cell — but Ponytail **inverts the direction**: the others spend heavy rigor on *validating the user's deliverable*; Ponytail spends almost nothing on the user's workflow and concentrates rigor on the *suppression instruction* and *self-QA of its own ruleset.* Keep separate; pair in comparison report as same-shape/opposite-target.

### Cluster C — Constraint/stance-not-pipeline (2-framework minority)
`ponytail--organizational--absence-of-orchestration-and-pipeline.md` + `open-spec--cognitive--stance-not-workflow-cognition.md` — the KB's two non-pipeline frameworks. A natural pairing for the comparison report's "minority architecture" section.

---

## 4. Taxonomy Recommendations

**No changes recommended. Full compliance confirmed.**

- **Naming**: All 116 Ponytail entries strictly obey `ponytail--<category>--<name>.md`. Zero violations; zero double-prefix or misspelled-prefix files.
- **Valid categories**: Every category segment maps to a valid v2.0 taxonomy category:
  - Assumptions: `agent-capability` (8), `llm-behavior` (9), `user-interaction` (5), `development-workflow` (5), `threat-model` (4) — all valid.
  - Patterns: `cognitive` (8), `behavioral` (8), `organizational` (9), `economic` (19) — all valid.
  - Interceptions: `thought` (7), `behavioral-guardrail` (10), `priority-override` (4), `attention-director` (6), `failure-mode-countermeasure` (5), `security-countermeasure` (2) — all valid.
  - Theories: one per spectrum (`autonomy`, `compliance`, `error`, `externalization`, `novelty`, `quality`, `specification`) — all valid.
- **No entry in the wrong category.** Spot-checked the high-risk "absence" entries (structural absences) — all classify cleanly under their existing category, consistent with how OpenSpec's absence entries were handled (taxonomy changelog 2026-05-07).
- **Taxonomy changelog**: The 2026-06-15 entry (taxonomy.md line 280) is present, its per-category counts **exactly match on-disk counts**, and it correctly records "No new categories." The note that "structural absences are valid classifications, not gaps" is sound.

The only observation worth carrying forward: Ponytail's **19 economic patterns** is the largest single category for any framework in the KB and reflects its nature as a cost-optimization framework — no taxonomic issue, just a distribution signature.

---

## 5. Stale Entries

**No stale entries. Version handling is correct.**

- **Version discrepancy (4.5.0 vs 0.1.0)**: Confirmed **no pillar entry treats 0.1.0 as the analyzed version.** Of the 116 entries, 0 reference `0.1.0`; 59 reference `v4.5`. The only file mentioning `0.1.0` is the framework report `frameworks/ponytail.md`, where it is correctly documented as a discrepancy: the four host manifests declare **4.5.0** (the analyzed/release version) while `package.json` carries a stale/unmaintained `0.1.0` pi-package descriptor, and the benchmark "v1–v4" lineage is a third independent numbering scheme. The report explicitly instructs: *"Treat 4.5.0 as the release version … do not treat them as a single version axis"* (lines 10–11, 219). Correct.
- No other staleness detected in the Ponytail set.
- Pre-existing staleness elsewhere: the 4 dangling refs in §1c (including the `gsd--` naming-variant) are the only stale pointers in the KB, all predating this integration.

---

## 6. Health Metrics

### Totals
| Pillar | Count |
|---|---|
| Assumptions | 281 |
| Patterns | 313 |
| Interceptions | 273 |
| Theories | 63 |
| **Total pillar entries** | **930** |

(Plus framework reports, comparisons, delivery-flows, and reviews — not counted above.)

### Per-framework (pillar entries, all 4 dirs)
| Framework | Entries |
|---|---|
| ai-sdlc | 179 |
| **ponytail (new)** | **116** |
| open-spec | 111 |
| prd-taskmaster | 110 |
| claude-code | 105 |
| bmad | 100 |
| spec-kit | 89 |
| get-shit-done | 68 |
| superpowers | 52 |
| **9 frameworks total** | **930** |

### Ponytail per-category distribution
- **Assumptions (31)**: agent-capability 8 · llm-behavior 9 · user-interaction 5 · development-workflow 5 · threat-model 4
- **Patterns (44)**: cognitive 8 · behavioral 8 · organizational 9 · economic 19
- **Interceptions (34)**: thought 7 · behavioral-guardrail 10 · priority-override 4 · attention-director 6 · failure-mode-countermeasure 5 · security-countermeasure 2
- **Theories (7)**: one per spectrum

All counts match the integration manifest and the taxonomy changelog exactly.

### Cross-reference density
- **Ponytail**: 220 outbound `*.md` references across 116 entries → **1.9 refs/entry** (well above KB average; reflects rich cross-framework contrasting).
- **KB-wide**: 1,103 outbound `*.md` references across 930 entries → **1.2 refs/entry**.

### Ponytail INDEX.md coverage
- **116 / 116** entries linked in INDEX.md — **100% coverage.**
- Each entry appears **exactly once** (0 missing, 0 duplicated).
- **0** Ponytail tokens in INDEX.md fail to resolve to a real file.

### Reference integrity
- Ponytail broken refs (wikilinks + explicit `.md`): **0**
- KB-wide broken explicit `.md` refs: **4** (all pre-existing open-spec/bmad/gsd, §1c)
- KB-wide broken wikilinks `[[…]]`: **0**

---

## Summary

The Ponytail v4.5.0 integration is **clean and ready**. No critical issues attributable to it: zero internal contradictions (the model-agnostic tension is resolved), zero broken references, 100% exact INDEX coverage, full taxonomy compliance, and correct version handling. The four cross-framework contradictions in §2 are the valuable, expected payload for the comparison report — Ponytail is the KB's first reduction framework and cleanly opposes the eight orchestrators on cost-quality, fast-path, orchestration, and process-vs-quality axes. The only KB hygiene debt is 4 pre-existing dangling references (§1c), none of which involve Ponytail.
