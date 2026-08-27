# Knowledge Base Consistency Report

**Date**: 2026-05-08
**Trigger**: Post-integration scan after PRD-Taskmaster v3.0.0 analysis (framework report `frameworks/prd-taskmaster.md`, 49 assumptions, 39 patterns, 15 interceptions, 7 theories, INDEX.md updated to 726 lines).
**Agent role**: consistency-checker (`agents/consistency-checker.md`).
**Prior report**: `consistency-report-2026-05-07.md` (post-OpenSpec).

---

## 1. Health metrics

### Corpus snapshot

| Metric | Pre-PRD (2026-05-07) | Post-PRD (2026-05-08) | Delta |
|--------|---------------------:|----------------------:|------:|
| Frameworks analyzed | 6 | **7** | +1 |
| Assumption files | 153 | **202** | +49 |
| Pattern files | 175 | **214** | +39 |
| Interception files | 155 | **170** | +15 |
| Theory files | 42 | **49** | +7 |
| Total pillar entries | 525 | **635** | +110 |
| Framework reports | 6 | 7 | +1 |
| INDEX.md lines | 599 | 726 | +127 |
| INDEX.md `- [` link entries | ~530 | 649 | +~119 |

### PRD-Taskmaster sub-totals (per category)

- **Assumptions**: 49 — agent-capability 15, llm-behavior 14, development-workflow 9, threat-model 6, user-interaction 5.
- **Patterns**: 39 — organizational 12, economic 11, cognitive 7, behavioral 8, plus 1 cross-pattern (`organizational/tool-routing-by-determinism`).
- **Interceptions**: 15 — behavioral-guardrail 5, failure-mode-countermeasure 3, security-countermeasure 2, attention-director 2, priority-override 2, thought 1.
- **Theories**: 7 (one per spectrum — full coverage).

### INDEX.md coverage

- **0 PRD-Taskmaster entries missing from INDEX.md** (all 110 pillar entries verified). 
- INDEX.md is now 726 lines, well past the historical 200-line truncation cap noted in older docs but consistent with the established 599-line precedent. **Recommendation**: continue accepting growth; consider per-framework collapse markers in a later pass if browsing usability degrades.

### Cross-reference density (rough)

- Each PRD-Taskmaster theory cites 5–7 assumptions, 4–6 patterns, and 3–5 interceptions, plus a 7-row cross-framework comparison table — yielding roughly 110–130 valid cross-references per theory. Aggregate ≈ 800 outbound refs from theories alone.
- Average pillar entry has 4–8 cross-references (mostly to other PRD-Taskmaster siblings). High intra-framework density; lighter cross-framework density (concentrated in theory tables).

---

## 2. Critical issues

### 2.1 Three forward-references in `patterns/prd-taskmaster--organizational--tool-routing-by-determinism.md` are unresolved

The pattern's "Relies On Assumptions" block lists three refs marked `(expected)` that were never created:

| Cited ref | Status | Likely intended target |
|-----------|--------|------------------------|
| `prd-taskmaster--llm-behavior--variance-on-deterministic-operations` | **MISSING** | `prd-taskmaster--llm-behavior--no-novelty-detection-uniform-process` (closest existing) — or create the missing entry |
| `prd-taskmaster--agent-capability--script-py-available` | **MISSING** | `prd-taskmaster--agent-capability--python3-shell-subprocess-availability` (existing) |
| `prd-taskmaster--agent-capability--ask-user-question-available` | **MISSING** | `prd-taskmaster--agent-capability--ask-user-question-tool-availability` (existing — exact match by intent) |

**Severity**: medium. The `(expected)` annotation signals authorial intent to forward-reference, and **two of three** forward-references already have realized siblings under slightly different names. The third (variance-on-deterministic-operations) is genuinely missing — it could either be created as a new assumption, or the cite could be retargeted to an existing assumption.

**Action**: retarget the two cites to existing entries, decide whether to author the variance-on-deterministic-operations assumption or fold into existing prose.

### 2.2 Three cross-references in `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` are unresolved

The "Based On Assumption" block at lines 99–101 lists three refs; only one resolves:

| Cited ref | Status |
|-----------|--------|
| `prd-taskmaster--llm-behavior--vague-language-as-failure-signal` | **OK** (this is the forward-ref you flagged in the brief — it now resolves cleanly) |
| `prd-taskmaster--quality-theory--measurability-as-prerequisite-of-correctness` | **MISSING** |
| `prd-taskmaster--user-interaction--engineer-audience-expects-numbers` | **MISSING** |

The "Related Interceptions" block also references `prd-taskmaster--behavioral-guardrail--quantify-goals-tip` — **MISSING**.

**Severity**: medium. The `vague-language-as-failure-signal` forward-reference (the one specifically called out in the brief as the post-edit replacement) **resolves correctly** — that fix held. But three other neighboring cross-refs are stale. Two of these (`quality-theory--…`, `user-interaction--…`) are themselves shaped like assumption slugs but use a *theory-type* prefix in the second segment, suggesting authorial confusion between theories (which live in `theories/`) and assumptions about quality/audience (which would live in `assumptions/`).

**Action**: either create the missing assumptions or replace these citations with their nearest existing siblings (`prd-taskmaster--user-interaction--user-is-technical-engineer-author` covers the audience claim; the measurability-as-prerequisite claim has no exact home — it is closest to the `quality-theory--rubric-upstream-validators-downstream` theory entry).

### 2.3 Minor naming convention oddity

- **`prd-taskmaster--development-workflow--task-count-is-1.5x-requirements.md`** contains a literal `.` between "1" and "5". The convention says "lowercase, hyphens"; "1.5x" is a numerical fact in the descriptive name. The taxonomy is silent on digits and dots, and this is a *legitimate* description (1.5× multiplier), but it is the only `.` in any pillar filename across the entire KB and tools that pattern-match `[a-z0-9-]+` will skip it. **Recommendation**: rename to `task-count-is-1-5x-requirements.md` or accept as a documented exception.

### 2.4 Taxonomy changelog has no 2026-05-08 PRD-Taskmaster entry

`taxonomy.md` ends at the 2026-05-07 OpenSpec changelog block. Each prior framework integration appended a changelog entry (with edge-case notes). **Action**: append a short PRD-Taskmaster entry summarizing the integration and the edge cases listed in §5 below.

---

## 3. Cross-framework spectrum table

This synthesizes the seven theory dimensions across all seven analyzed frameworks. Cells are taken from each framework's own `theories/<fw>--<theory-type>--…md` file; positions are paraphrased to fit the table.

| Theory | PRD-Taskmaster | Superpowers | Get-Shit-Done | BMAD | Spec Kit | Claude Code | OpenSpec |
|--------|----------------|-------------|---------------|------|----------|-------------|----------|
| **Error** | architectural primary (vague-spec contagion) + psychological secondary (CLAUDE.md.template) | psychological (rationalization) | architectural (context rot) | psychological-leaning hybrid (undisciplined execution) | cognitive-quality midpoint | hybrid (psychological on verification, architectural on security) | architectural (state cascade and presumption) |
| **Compliance** | bifurcated: structure-based for skill, persuasion-based for output template | persuasion-based (parahuman) | structure-based (constraint engineering) | layered psychological + structural | structure-based (templates, caps) | three-register hybrid | structure-based (Zod + JSON contract) |
| **Quality** | hybrid by phase: process upstream (rubric), outcome downstream (validators + USER-TEST) | process-correct | outcome-correct (goal-backward) | process-correct with outcome backstop | process-correct (specification quality) | process-correct + adversarial disconfirmation | outcome-leaning hybrid (auditable, no hard-stop) |
| **Specification** | bucketed discovery → rubric translation (hybrid) | formal-translation (gates) | collaborative-discovery (Dream→Spec) | expert-facilitated discovery (multi-persona) | formal-translation with recommendations | mode-dependent hybrid (plan vs auto) | mid-spectrum, leaning formal (RFC-2119 deltas with explore buffer) |
| **Autonomy** | graduated ladder + hardcoded cadence floor (5-task USER-TEST) | constant oversight | graduated with deviation rules | center: planning oversight + impl autonomy | stage-boundary oversight | multidimensional + hardcoded floor | graduated, warn-not-halt |
| **Novelty** | strongly uniform (extreme; complexity tag is decorative) | uniform | adaptive by discovery level | adaptive, user-directed (personas) | uniform with optional depth | split: uniform safety + adaptive intelligence | adaptive via profiles + expanded workflows |
| **Externalization** | strongly prosthetic + mechanical-substitution (script.py + state files) | cognition-in-context (skills) | prosthetic (file-distributed) | prosthetic with JIT loading | hybrid (artifact cascade) | strongly prosthetic (5 distinct structures) | strongly prosthetic (CLI + filesystem) |

### Position cluster observations

- **Two strongly-uniform-novelty frameworks**: PRD-Taskmaster and Superpowers — but for *opposite reasons* (PRD-Taskmaster: pipeline-uniform; Superpowers: process-uniform). Worth a comparison note.
- **Two strongly-architectural-error frameworks**: PRD-Taskmaster and Get-Shit-Done — but PRD-Taskmaster's architectural failure is *content-shaped* (vague language) while GSD's is *context-shaped* (rot). These are sibling theories, not the same theory.
- **The autonomy axis has zero "constant-oversight" frameworks except Superpowers** — graduated-autonomy variants dominate. PRD-Taskmaster's hardcoded cadence floor + ladder structure is closest to Claude Code's hardcoded floor + multidimensional configuration; both pair "user-configurable upper bound" with "non-negotiable lower bound."
- **Compliance has no clear majority position**: structure-only (GSD, Spec Kit, OpenSpec), persuasion-only (Superpowers), and hybrid (BMAD, Claude Code, PRD-Taskmaster bifurcated). PRD-Taskmaster's bifurcation is novel: it picks structure-based for the *skill author* (no CRITICAL markers in SKILL.md v3) and persuasion-based for the *deployed agent context* (CLAUDE.md.template retains MANDATORY/STOP).

---

## 4. Cross-framework contradictions worth investigating

These are *productive* disagreements, not bugs. The KB should preserve them as analytical material; future `comparisons/` work can synthesize them.

### 4.1 Model tiering vs. model uniformity

| Position | Frameworks | Mechanism |
|----------|-----------|-----------|
| Model-tiering matches task complexity | **BMAD** (`agent-capability--model-tiering-optimizes-cost-and-quality`), **Get-Shit-Done** (`llm-behavior--model-tiers-match-task-complexity`), **Superpowers** (`agent-capability--model-tiering-matches-task-complexity`), **Claude Code** (`patterns/claude-code--economic--model-tiering-haiku-for-exploration`) | Different agents/skills target different model tiers; cheaper models for routine, smarter for hard |
| Model-agnostic with implicit tiers | **BMAD** (`llm-behavior--model-agnostic-with-implicit-tiers`) — co-existing with the above | Personas don't name models but presume capability bands |
| **No tiering / uniform allocation** | **PRD-Taskmaster** (`agent-capability--no-model-tiering-uniform-cost`, `economic--uniform-model-allocation-absence`), **Spec Kit** (`llm-behavior--no-model-tiering-needed`), **OpenSpec** (`patterns/open-spec--economic--uniform-high-tier-model-recommendation`) | Whatever model the user runs handles every step |

**Real disagreement**. PRD-Taskmaster's analysis explicitly argues uniform-cost is a *consequence of trusting the rubric*: the deterministic 13-check validator means the model's variability is bounded by the script's determinism, so model-tiering is moot. BMAD/GSD/Superpowers argue the opposite: the model *is* the variance, so tier-by-task-difficulty.

**Suggested follow-up**: `comparisons/model-tiering-spectrum.md` cataloging the seven frameworks' positions with cause-and-effect explanations. This is a high-value synthesis target — the model-tiering question maps to deeper assumptions about where variance lives (model vs. structure).

### 4.2 Cascade containment: time-bounded vs. failure-count-bounded

- **PRD-Taskmaster** (`threat-model--cascade-bounded-by-checkpoint-not-failure-count`): cascade is bounded by *5-task time/cadence*. Up to 5 failures, skips, or silent-defers can accumulate before the next USER-TEST. No failure-count circuit breaker.
- **BMAD** (`threat-model--three-failure-halt-prevents-cascading-errors`): 3 consecutive failures → HALT. Cascade is bounded by *failure count*.
- **Spec Kit** (`threat-model--isolated-failure-no-cascade-defense`): no explicit cascade defense.
- **OpenSpec** (`threat-model--cascade-silent-scenario-loss-on-parallel-archive`): cascade is named as a *known unaddressed risk*, not a defended-against threat.
- **Claude Code** (`threat-model--shared-infrastructure-cascades-are-disproportionately-risky`): cascade defenses are shared-infrastructure-aware (rate limits, security monitor).

**Real disagreement**. Two competing theories of cascade:
- *Time-shaped* (PRD-Taskmaster): "humans will catch any accumulated damage in the next checkpoint window."
- *Severity-shaped* (BMAD): "after N failures, the agent is unrecoverable in this context — halt immediately."

Time-shaped trusts the human; severity-shaped trusts the failure signal. PRD-Taskmaster's Full Autonomous mode is interesting because it *retains the time-shape but auto-completes the human gate*, effectively removing the cascade defense entirely.

**Suggested follow-up**: comparison entry on cascade defense theory, paired with Spec Kit's "no defense" and OpenSpec's "named risk" positions.

### 4.3 Vague-language interception: penalty vs. flag

- **PRD-Taskmaster** (`thought--vague-language-pattern-scan`): closed 15-word list, regex-detected, deterministic *score penalty* (capped at 5 points), can drop PRD into NEEDS_WORK threshold.
- **Spec Kit** (`thought--ambiguity-quantification-directive` + `failure-mode-countermeasure--anti-vague-specification`): vague adjectives flagged for quantification; **no numeric penalty**, no soft-gate threshold.

**Real disagreement, same target failure mode**. Both frameworks identify "vague adjectives → unmeasurable spec → unverifiable implementation" as a primary failure pattern. They disagree on the intervention shape:
- PRD-Taskmaster: *enforced via score* (a soft gate the user can override).
- Spec Kit: *advisory* (an attention director without quantitative consequence).

This pairs with the broader compliance-theory split: PRD-Taskmaster's bifurcated architecture allows it to enforce structurally on the PRD (which is a script-validated artifact) while leaving prose-level guidance advisory. Spec Kit's templates-and-caps approach uses purely advisory mechanisms.

**Suggested follow-up**: a `comparisons/vague-language-defense-spectrum.md` cataloging interception styles for the same failure mode. Three known approaches: regex penalty (PRD-Taskmaster), advisory directive (Spec Kit), semantic clustering (BMAD `thought--anti-bias-semantic-clustering-countermeasure`).

### 4.4 TDD as default vs. testing-as-optional

- **TDD universal/default**: Superpowers (`tdd-is-universal-methodology`), BMAD (`tdd-red-green-refactor-is-default`), PRD-Taskmaster (`tdd-is-default-process-model`).
- **Testing optional**: Spec Kit (`testing-is-optional`).
- **Implicit/not-extracted**: Get-Shit-Done, Claude Code, OpenSpec — none of these have a TDD-stance assumption file extracted.

**Suggested follow-up**: extract Get-Shit-Done's, Claude Code's, and OpenSpec's TDD stance, then a comparison entry. The 3-vs-1 split with three frameworks unrepresented is conspicuous. PRD-Taskmaster's TDD entry is *script-enforced* (gen-test-tasks emits the test-file-creation tasks unconditionally), which is structurally stronger than Superpowers/BMAD's persuasion-shaped TDD enforcement.

### 4.5 Other theory-spectrum positions worth synthesizing

(Not full contradictions, but *position triples* where PRD-Taskmaster sits alongside two other frameworks at one end of a spectrum, useful for future `comparisons/`.)

- **Strongly uniform novelty**: PRD-Taskmaster + Superpowers vs. all others.
- **Strongly architectural error**: PRD-Taskmaster + Get-Shit-Done + OpenSpec (with different *content* for "architectural").
- **Strongly prosthetic externalization**: PRD-Taskmaster + GSD + BMAD + Claude Code + OpenSpec (5 of 7) — Superpowers is the outlier with cognition-in-context.

These cluster patterns suggest the seven theories are **not orthogonal axes**: novelty-uniform frameworks tend to have script-enforceable compliance (because uniform pipelines are scriptable), and prosthetic-externalization frameworks tend to have architectural error theories (because externalized state is the threat surface). Worth a meta-comparison.

---

## 5. Taxonomy recommendations

### 5.1 `tool-routing-by-determinism` classification — defensible but worth re-examining

Phase 2b flagged this as `organizational/pipeline` but noted uncertainty whether it is really a *meta-pattern*. Reading the entry, it is best understood as an **organizational design rule** that *generates* pipelines, not a pipeline itself. The three sub-beliefs cited are about *where to put variance*, which is closer to the **economic** domain (variance allocation = cost allocation) or a new **meta-pattern** category.

**Recommendation**: keep current classification (organizational/pipeline) for now; flag for meta-pattern review if a *second* framework introduces a similar tool-routing-by-determinism scheme. OpenSpec's `cognitive--cli-mediated-ground-truth` is the closest sibling; if a third framework arrives, consider adding a `meta-pattern` domain.

### 5.2 `embedded-script-stub-divergence` classification fits — but it is unique in the corpus

The new assumption `prd-taskmaster--agent-capability--embedded-script-stub-divergence.md` is classified `agent-capability` and reads as a **threat-model adjacent** issue (the dogfooded version drifts from the materialized version, creating silent capability differences for users). Current `agent-capability` placement is correct — it describes what the agent *can do* on a fresh install — but its source-of-truth/dogfood-divergence aspect is unprecedented in the corpus.

**Recommendation**: accept the current classification; if a future framework introduces similar embed-and-stub patterns, consider an `assumption-distribution-vs-runtime-truth` cross-cutting category note. No taxonomy change needed.

### 5.3 PRD-Taskmaster fills `economic` heavily — 11 economic patterns

PRD-Taskmaster contributes 11 of the 39 PRD patterns to the `economic` domain (28%). This is consistent with Claude Code's emphasis on economic patterns and reflects the framework's cost-allocation structure (4-mode autonomy ladder, fixed cadence, retry-once-skip, explicit task sizing). No taxonomic stress; the `economic` domain handles it.

### 5.4 No new categories needed

All 110 PRD-Taskmaster pillar entries fit the v2.0 taxonomy without strain. Edge cases are minor and defensible. **Recommendation**: append a 2026-05-08 entry to `taxonomy.md` changelog summarizing this scan and the edge notes above.

---

## 6. Stale entries

### 6.1 Prior consistency-report follow-ups still hold

Sampled `consistency-report-2026-05-07.md` flagged:
- §1.1 `comparisons/superpowers-vs-get-shit-done.md` missing → **stub now exists** ✅
- §1.2 OpenSpec theory broken relative links → **fixed; sibling links use `../`** ✅ (spot-checked `theories/open-spec--autonomy-theory--selection-and-warn-not-halt.md` — uses `../assumptions/…` correctly)
- §6.4 calibrated-severity duplication → unresolved but marked optional; **status unchanged** (acceptable).

None of yesterday's flags got worse.

### 6.2 Older entries that the PRD-Taskmaster analysis suggests should be reconsidered

- **`assumptions/bmad--llm-behavior--model-agnostic-with-implicit-tiers.md`**: BMAD now has *both* `model-tiering-optimizes-cost-and-quality` and `model-agnostic-with-implicit-tiers` simultaneously — a tension that PRD-Taskmaster's cleaner stance throws into relief. Worth a brief reconciliation note in BMAD; not a bug.
- **`reviews/spec-kit-review.md` and `assumptions/spec-kit--llm-behavior--no-model-tiering-needed.md`**: Spec Kit's no-tiering assumption *now has a clearer sibling* in PRD-Taskmaster's `no-model-tiering-uniform-cost`. Spec Kit's entry could cross-reference PRD-Taskmaster as a parallel position; current cross-framework section in Spec Kit's theory entries does not yet acknowledge PRD-Taskmaster (because it pre-dates this integration). Optional update.
- **`patterns/superpowers--*--tdd-is-universal-methodology`** and similar: now sit in a 3-vs-1 split with Spec Kit. Worth a comparison entry rather than per-file edits.
- **All theory entries for the 6 prior frameworks**: their `Cross-Framework Comparison` tables do **not** yet include PRD-Taskmaster rows. This is expected (those entries pre-date the new framework) but creates ongoing drift: every time a framework is added, all prior theory tables become 1 row out-of-date. **Recommendation**: address as part of `comparing-frameworks` synthesis work, not as a single sweep.

### 6.3 No file-system staleness detected

No `prd-taskmaster--*` files reference paths in the source framework that have been deleted or moved (sampled 5; all source paths are stable PRD-Taskmaster `script.py` line ranges, `SKILL.md`, `templates/CLAUDE.md.template`, `reference/*.md`).

---

## 7. Recommendation: PASS-WITH-FIXES

The PRD-Taskmaster integration is **substantively complete and analytically rich**. All 110 pillar entries are present in INDEX.md, naming conventions hold (with one minor `1.5x` dot edge case), the seven theory entries have complete 7-row cross-framework comparison tables, and no cross-framework logical contradictions are bugs — the disagreements identified are *productive analytical material* worthy of future `comparisons/` work.

### Required fixes (low-effort)

1. **Retarget or create the 3 missing forward-references** in `patterns/prd-taskmaster--organizational--tool-routing-by-determinism.md` (§2.1).
2. **Retarget or create the 3 missing cross-references** in `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` (§2.2). Note: the *specific* forward-ref called out in the brief (`vague-language-as-failure-signal`) **resolves correctly** — that fix held. The three remaining issues are different cross-refs in the same entry.
3. **Append a 2026-05-08 changelog entry** to `taxonomy.md` (§2.4).
4. *Optional*: rename `task-count-is-1.5x-requirements.md` → `task-count-is-1-5x-requirements.md` (§2.3).

### Recommended next steps (synthesis work)

1. **`comparisons/model-tiering-spectrum.md`** — high-value cross-framework synthesis covering the 7-framework spread (§4.1).
2. **`comparisons/cascade-defense-theory.md`** — time-bounded vs failure-count-bounded vs no-defense (§4.2).
3. **`comparisons/vague-language-defense-spectrum.md`** — penalty vs advisory vs semantic-clustering (§4.3).
4. **Theory-table backfill plan**: when next framework is integrated (8th), batch-update all prior frameworks' theory tables to include PRD-Taskmaster rows. This is the only sustainable way to maintain the cross-framework comparison tables.

### Scope notes

- Per the time-budget rules, intra-PRD-Taskmaster correctness was not exhaustively re-verified — synthesis-reviewer's PASS-WITH-FIXES (already applied) is treated as authoritative for that.
- Prior consistency-report-2026-05-07 issues were spot-checked for regression; none found.

---

*End of report.*
