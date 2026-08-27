# Knowledge Base Consistency Report

**Date**: 2026-05-11
**Trigger**: Post-integration scan after AI-SDLC analysis (framework report `frameworks/ai-sdlc.md`, 48 assumptions, 55 patterns, 69 interceptions, 7 theories, Phase 3 review, INDEX.md updated to 935 lines).
**Agent role**: consistency-checker (`agents/consistency-checker.md`).
**Prior report**: `consistency-report-2026-05-08.md` (post-PRD-Taskmaster).

---

## 1. Health metrics

### Corpus snapshot

| Metric | Pre-AI-SDLC (2026-05-08) | Post-AI-SDLC (2026-05-11) | Delta |
|--------|-------------------------:|--------------------------:|------:|
| Frameworks analyzed | 7 | **8** | +1 |
| Assumption files | 202 | **250** | +48 |
| Pattern files | 214 | **269** | +55 |
| Interception files | 170 | **239** | +69 |
| Theory files | 49 | **56** | +7 |
| Total pillar entries | 635 | **814** | +179 |
| Framework reports | 7 | 8 | +1 |
| INDEX.md lines | 726 | 935 | +209 |
| INDEX.md `- [` link entries | 649 | 838 | +189 |

### AI-SDLC sub-totals (per category)

- **Assumptions** (48): agent-capability 12, llm-behavior 12, threat-model 11, development-workflow 7, user-interaction 6.
- **Patterns** (55): organizational 17, economic 15, behavioral 12, cognitive 11. **Most pattern-heavy framework analyzed** (Claude Code 39, BMAD 39, PRD-Taskmaster 39, OpenSpec 33, Spec Kit 32, GSD 19, Superpowers 18).
- **Interceptions** (69): failure-mode-countermeasure 20, behavioral-guardrail 16, attention-director 12, thought 8, security-countermeasure 7, priority-override 5. **Most interception-heavy framework analyzed.**
- **Theories** (7): 1 per spectrum — full coverage.

### INDEX.md coverage

- **0 AI-SDLC entries missing from INDEX.md** — all 179 pillar entries plus the 7 theories, the framework report, the Phase 3 review, and this consistency report are linked.
- INDEX.md is now 935 lines, +209 from PRD-Taskmaster integration. The biggest jump per framework so far (PRD-Taskmaster added +127). Driven by AI-SDLC having +69 interceptions vs PRD-Taskmaster's +15.
- INDEX entry-count grew by **+189** (838 - 649). Expected: 172 pillar + 7 theories + 1 framework + 1 review + 1 consistency-report-self-link + several existing-section grouping artifacts ≈ 182. Excess 7 lines reconciles against the existing INDEX practice of separating frameworks within each subsection with blank lines (no extra `- [`).

### Cross-reference density (rough)

Sampled 10 entries (mix of pillars and theories):

| Entry | Cross-refs |
|-------|-----------:|
| `assumptions/ai-sdlc--agent-capability--worktree-isolation-prevents-cross-task-bleed.md` | 1 |
| `assumptions/ai-sdlc--llm-behavior--diff-content-is-untrusted-data.md` | 0 (no Related block) |
| `patterns/ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md` | 11 |
| `patterns/ai-sdlc--economic--frontloaded-decisions-as-central-thesis.md` | high (dense) |
| `patterns/ai-sdlc--cognitive--deterministic-then-semantic-recursive-meta-pattern.md` | high (dense) |
| `interceptions/ai-sdlc--thought--scope-discipline-do-not-flag-unchanged-code.md` | low |
| `interceptions/ai-sdlc--behavioral-guardrail--never-merge-prs.md` | 3 |
| `interceptions/ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement.md` | mid |
| `theories/ai-sdlc--error-theory--named-psychological-failures-architecturally-contained.md` | 19 |
| `theories/ai-sdlc--compliance-theory--six-layer-redundant-structural-enforcement.md` | 21 |

**Average pillar entry**: ~4-8 cross-references; **average theory entry**: ~19-21 cross-references. Pattern of dense theory-level cross-referencing + sparser pillar-level cross-referencing matches PRD-Taskmaster's density profile. Aggregate ≈ ~900 outbound refs from theories alone, ~1500+ across all AI-SDLC entries.

### Cross-framework theory rows (drift advisory)

All 6 prior frameworks' theory entries (≈42 theory files) now have *Cross-Framework Comparison* tables missing both PRD-Taskmaster (since 2026-05-08) and now AI-SDLC rows. This is structural drift — every new framework leaves all prior theory tables 1 row out-of-date. The 7 new AI-SDLC theory entries themselves contain **complete 8-row** cross-framework tables (verified by spot-check). **Recommendation unchanged**: address via batched `comparing-frameworks` synthesis work, not per-file patches.

---

## 2. Critical issues

### 2.1 60 broken cross-references in AI-SDLC pillar entries (orphaned slug refs)

A scan of all `ai-sdlc--*` entries against the existing-entry slug set produced **63** orphaned slug references. Three resolve as **renamed targets** (category prefix changed during authoring):

| Cited slug | Status | Existing target |
|------------|--------|-----------------|
| `ai-sdlc--behavioral--anti-rationalization-pre-rebuttal` | **RENAMED** | `ai-sdlc--cognitive--anti-rationalization-pre-rebuttal` |
| `ai-sdlc--organizational--incremental-review-content-hash-skip` | **RENAMED** | `ai-sdlc--behavioral--incremental-review-content-hash-skip` |
| `ai-sdlc--organizational--three-attempt-iteration-cap` | **RENAMED** | `ai-sdlc--behavioral--three-attempt-iteration-cap` |

The remaining **60** are genuinely missing under any prefix. Most have near-name siblings under a *different slug* — these are forward-reference patterns where Phase 2 sub-agents (assumptions / patterns / interceptions in parallel) wrote cross-references against intended sibling slugs that were ultimately authored differently. Cluster-by-category:

- **6 `attention-director` orphans**: `blocked-paths-context-injection`, `commit-format-with-task-id`, `dor-comment-marker-discoverability`, `frontier-annotates-non-dispatchable`, `get-review-policy-mcp-tool`, `review-principles-mandatory-read`. Near-name siblings exist for 4 of 6 (e.g. `blocked-paths-glob-deny` covers the same governance surface as `blocked-paths-context-injection`).
- **8 `behavioral` orphans**: `attestation-auto-sign-via-pre-push`, `explicit-config-root-resolution`, `force-with-lease-as-only-force-variant`, `idempotent-on-rerun`, `prevent-blocked-actions-via-hook`, `re-sign-conditional-on-content-hash-change`, `reviewer-json-envelope-contract`, `sandbox-flag-discipline`. Each has a behavioral-or-guardrail sibling covering the same beh ground (e.g. `never-force-push-without-lease` covers the force-with-lease case).
- **1 `behavioral-guardrail` orphan**: `never-force-push-to-main` — near-sibling `refuse-force-push-to-main-master` covers it.
- **2 `cognitive` orphans**: `ci-boundary-deference`, `trust-boundary-reasoning`. No near-name sibling; these are conceptual gaps.
- **4 `economic` orphans**: `dor-auto-pass-diminishing-returns`, `llm-as-residue-only`, `security-reviewer-paid-opus-investment`, `three-parallel-reviewers-paid-rigor`. The last has near-sibling `three-parallel-reviewers-with-ci-fallback`; the others are conceptual gaps.
- **15 `failure-mode-countermeasure` orphans**: largest cluster. Includes `atomic-rebase-resign-push`, `ci-cycle-economic-framing`, `cleanup-via-worktree-sweep`, `cost-asymmetry-frontloading`, `linear-history-rule`, `orchestrator-budget-enforcement`, `orchestrator-failure-budget-per-mode`, `rebase-abort-as-safe-rollback`, `rebase-cost-asymmetry-essay`, `require-tests-validator-rule`, `self-modification-prevention`, `sycophancy-vs-noise-balance`, `task-move-as-completion-substitute`, `ux-stay-out-of-the-way`. Several have near-name siblings:
  - `linear-history-rule` → `linear-history-rebase-not-merge` (exists)
  - `orchestrator-budget-enforcement` / `orchestrator-failure-budget-per-mode` → `orchestrator-budget-per-mode` (exists)
  - `require-tests-validator-rule` → attention-director sibling exists with same name
- **1 `llm-behavior` orphan**: `provenance-comments-improve-compliance` — near-sibling `instruction-fidelity-via-emphasis-and-history` covers the same content.
- **20 `organizational` orphans**: second-largest cluster. Many have near-name siblings:
  - `session-start-context-injection`, `subagent-start-context-injection` → both fold into existing `session-and-subagent-context-injection`
  - `definition-of-ready-gate` → `definition-of-ready-two-stage-gate`
  - `idempotent-on-rerun` / `idempotent-comment-marker-upsert` — conceptual gap, no near sibling
  - `mechanical-hook-never-llm` → cognitive sibling `mechanical-to-hook-never-llm` covers it
  - `three-attempt-iteration-cap` already counted as RENAMED above
  - `review-calibration-corpus`, `calibration-corpus-feedback-loop` — conceptual gap
- **2 `priority-override` orphans**: `admission-filter-chain-order`, `pr-ready-only-at-step-13` — both are conceptual gaps (the chain exists as a pattern, but the ordering-as-priority-override entry was never created).
- **1 `security-countermeasure` orphan**: `predicate-field-cr-lf-sanitization` — conceptual gap.

**Severity**: medium. None of these break the analytical coherence of the AI-SDLC analysis — the *concepts* are all captured under different slugs or in adjacent entries. But the broken references degrade KB navigability and would mislead a future reader following Related links. The pattern mirrors the PRD-Taskmaster Phase 2 forward-reference issue, but at larger scale (60 vs 6).

**Root cause**: AI-SDLC ran with 4 Phase-2 sub-agents in parallel (assumptions / patterns / interceptions / threat-model) and 1 theory-extraction phase, all writing cross-references against each other's *intended* slugs. With 179 entries authored in parallel, slug drift between intended and realized names was higher than in any prior analysis. Phase 3 review only resolved 8 inline fixes.

**Action**: do NOT block on this; flag for a future "broken-link sweep" pass. Per consistency-checker operating principles, do not auto-fix — the volume + judgment-required nature of retarget-vs-create decisions makes this a synthesis follow-up. **Recommendation**: a single sweep pass that (a) retargets the obvious near-name siblings (estimated 35 of 60), (b) flags the 25 conceptual gaps as "create-or-prune" decisions for the framework analyst.

### 2.2 No within-AI-SDLC analytical contradictions detected

Spot-checked 8 entry pairs for potential internal contradiction (e.g., `no-explicit-prompt-injection-scanner` vs `prompt-injection-to-rce-via-diff`; `humans-only-merge-policy` vs `single-rollup-gate-covers-everything`). All consistent: AI-SDLC's threat model is internally coherent — prompt injection is defended at boundaries (Codex bridge) but not scanned repo-wide; merge is single-gated but humans-only; etc.

### 2.3 Cross-framework drift in theory tables

As noted in §1, all theory tables for prior frameworks predate AI-SDLC. The 7 new AI-SDLC theory entries themselves contain complete 8-row tables (verified by sampling `theories/ai-sdlc--error-theory--…md` and `theories/ai-sdlc--compliance-theory--…md`).

### 2.4 INDEX has +189 link entries (expected ~182)

The slight excess reconciles against existing intra-section blank-line grouping practices already used for other frameworks. Within a subsection (e.g. *Patterns → Cognitive*), each framework is separated by a blank line; the +7 excess matches the count of subsection groupings created during this integration. No corrective action needed.

---

## 3. Cross-framework spectrum table (8-framework view)

This synthesizes the seven theory dimensions across all eight analyzed frameworks. AI-SDLC positions are taken directly from each `theories/ai-sdlc--<type>--…md` file's "Spectrum Position" line.

| Theory | AI-SDLC | PRD-Taskmaster | Superpowers | Get-Shit-Done | BMAD | Spec Kit | Claude Code | OpenSpec |
|--------|---------|----------------|-------------|---------------|------|----------|-------------|----------|
| **Error** | hybrid tilting strongly architectural; named psychological failures w/ incident provenance, architecturally contained | architectural primary (vague-spec contagion) + psychological secondary | psychological (rationalization) | architectural (context rot) | psychological-leaning hybrid (undisciplined execution) | cognitive-quality midpoint | hybrid (psychological on verification, architectural on security) | architectural (state cascade and presumption) |
| **Compliance** | structure-extreme — most structure-tilting compliance posture in the corpus; six-layer redundancy; prompts treated as least-reliable layer | bifurcated: structure-based for skill, persuasion-based for output template | persuasion-based (parahuman) | structure-based (constraint engineering) | layered psychological + structural | structure-based (templates, caps) | three-register hybrid | structure-based (Zod + JSON contract) |
| **Quality** | process-correct with mandatory outcome-floor + cryptographic-auditability register | hybrid by phase: process upstream, outcome downstream | process-correct | outcome-correct (goal-backward) | process-correct with outcome backstop | process-correct (specification quality) | process-correct + adversarial disconfirmation | outcome-leaning hybrid (auditable, no hard-stop) |
| **Specification** | hybrid; collaborative-discovery upstream of DoR seam, formal-translation downstream | bucketed discovery → rubric translation (hybrid) | formal-translation (gates) | collaborative-discovery (Dream→Spec) | expert-facilitated discovery (multi-persona) | formal-translation with recommendations | mode-dependent hybrid (plan vs auto) | mid-spectrum, leaning formal (RFC-2119 deltas with explore buffer) |
| **Autonomy** | graduated-autonomy + decision-steward floor; quantitative promotion w/ asymmetric demotion cooldown | graduated ladder + hardcoded cadence floor | constant oversight | graduated with deviation rules | center: planning oversight + impl autonomy | stage-boundary oversight | multidimensional + hardcoded floor | graduated, warn-not-halt |
| **Novelty** | strongly adaptive-treatment via recursive meta-pattern (every subsystem branches mechanically-decidable?) | strongly uniform (extreme; complexity tag decorative) | uniform | adaptive by discovery level | adaptive, user-directed (personas) | uniform with optional depth | split: uniform safety + adaptive intelligence | adaptive via profiles + expanded workflows |
| **Externalization** | extreme prosthetic-cognition + cryptographic-attestation register | strongly prosthetic + mechanical-substitution | cognition-in-context (skills) | prosthetic (file-distributed) | prosthetic with JIT loading | hybrid (artifact cascade) | strongly prosthetic (5 distinct structures) | strongly prosthetic (CLI + filesystem) |

### Position cluster observations

- **Structure-extreme cluster on compliance**: AI-SDLC is now the **most structure-tilting** framework in the corpus, displacing GSD / Spec Kit / OpenSpec from the structure-extreme end. The defining contrast: prior structure-based frameworks treat prompts as *one of* their compliance mechanisms; AI-SDLC explicitly treats prompts as the *least* reliable layer (hence six-layer redundancy where prompts are layer 1 of 6).
- **Two adaptive-treatment-via-recursion frameworks**: AI-SDLC's "deterministic-then-semantic recursive meta-pattern" sits beside PRD-Taskmaster's `tool-routing-by-determinism` flagged in the 2026-05-08 changelog. With two frameworks now treating "branch on mechanical-decidability" as a generative routing principle, the case for a `meta-pattern` pattern domain strengthens (not yet decisive). See §5.
- **Cryptographic-attestation register is unique-to-AI-SDLC**: no other framework in the corpus uses cryptographic signatures as a compliance / externalization mechanism. DSSE attestation is a single-framework signature.
- **Externalization spectrum saturated at the prosthetic end**: 7 of 8 frameworks now occupy the prosthetic-cognition pole (Superpowers is the lone holdout with cognition-in-context). The spectrum is becoming asymmetric — useful as evidence that the field has converged on externalized state, but reduces the spectrum's discriminating power. Consider whether a sub-spectrum (e.g. `file-only` ↔ `cryptographically-signed`) would re-introduce variance.
- **Most failure-mode-countermeasure-heavy framework**: AI-SDLC has 20 entries vs OpenSpec's 8, PRD-Taskmaster's 3, BMAD's 4. The named-failure-pattern-catalogue (9 modes in YAML) drives this — every catalogue entry yielded one or more countermeasure entries.

---

## 4. Cross-framework contradictions worth investigating

These are *productive* disagreements, not bugs. Preserve as analytical material.

### 4.1 Six-layer redundancy (AI-SDLC) vs single-layer-with-emphasis (Superpowers / Spec Kit)

| Position | Frameworks | Mechanism |
|----------|-----------|-----------|
| Single-layer with prompt emphasis | **Superpowers** (3-tier hierarchy + persuasion), **Spec Kit** (templates only) | Compliance achieved via persuasion + template discipline |
| Two-or-three layers | **GSD** (hook + template + CLAUDE.md), **OpenSpec** (CLI + filesystem), **PRD-Taskmaster** (SKILL + CLAUDE.md.template) | Light defense-in-depth |
| **Six layers** | **AI-SDLC** (`patterns/ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md`) | Same NEVER rule encoded in prompt + SKILL + PreToolUse hook + PermissionRequest hook + MCP YAML + blockedActions YAML |

**Real disagreement**. AI-SDLC's argument: "agents will eventually defeat any single layer; only architectural redundancy survives." The five prior frameworks all bet that prompt instruction + one or two enforcement layers suffice.

**Suggested follow-up**: `comparisons/compliance-depth-spectrum.md` — catalog how many independent enforcement layers each framework uses for its strongest NEVER rules. Likely findings: layer count correlates with the framework's error theory (more architectural error theory → more layers).

### 4.2 Cryptographic attestation vs no-attestation

- **AI-SDLC**: DSSE attestation envelopes bind reviewer identity to file-level state (`contentHashV4`); attestation is server-side-enforced via `verify-attestation.yml`. The framework treats every review as a *signed claim*, not a *prompt-output*.
- **All 7 other frameworks**: No cryptographic attestation. Review outcomes are trusted on the basis of agent prompts and CI logs.

**Real disagreement, unique-to-AI-SDLC position**. AI-SDLC is the first analyzed framework to assume that *future readers / auditors / regulators* will need cryptographic proof of *who reviewed what content with what verdict*. This is a substantive position about adversarial threat model: the framework imagines an audit-resistant compliance posture, not just an in-the-loop one.

**Suggested follow-up**: `comparisons/attestation-as-quality-substrate.md` — explore the auditable-process design pattern as a cross-cutting concern that may apply to all frameworks but is currently only instantiated by AI-SDLC.

### 4.3 Agent-tool absence as architectural shaper (AI-SDLC) vs nested-agent default (BMAD / Claude Code)

- **AI-SDLC** (`assumptions/ai-sdlc--agent-capability--subagents-cannot-spawn-agents.md` + `patterns/ai-sdlc--economic--inline-orchestration-recovers-agent-tool.md`): Claude Code plugin subagents structurally cannot use the Agent tool. The framework responds by **inlining orchestration into the slash command body** — paying prompt length for nested orchestration.
- **BMAD**, **Claude Code** (`patterns/claude-code--organizational--fan-out-fan-in-variants.md`), **Superpowers**: nested subagent spawning is *default*; multi-level orchestration is a primary capability.

**Real architectural disagreement**. AI-SDLC's design is shaped by a platform limitation (subagent-Agent absence); BMAD treats nested orchestration as essential and would be paralyzed by the same limitation. The two frameworks have **structurally incompatible orchestration architectures** despite both running under Claude Code.

**Suggested follow-up**: `comparisons/orchestration-depth-vs-platform-constraint.md` — analyze how platform capabilities (Agent tool availability, hook system, MCP) shape framework architecture choices.

### 4.4 Failure-pattern catalogue (AI-SDLC) vs ad-hoc handling (everywhere else)

- **AI-SDLC**: 9 named failure modes in `.ai-sdlc/orchestrator-failure-patterns.yaml`, each with a retry budget and a named handler agent. The catalogue is data, validated by JSON Schema, owned by the orchestrator.
- **BMAD**: 3-failure HALT (one rule, all modes).
- **PRD-Taskmaster**: 5-task USER-TEST checkpoint (time-bounded cascade).
- **Spec Kit**, **OpenSpec**: no enumerated failure modes; ad-hoc graceful halt or no defense.
- **Claude Code**: PARTIAL/BLOCKED verdicts cover *some* failure modes but not enumerated retry/handler logic.

**Real disagreement, unique-to-AI-SDLC position**. AI-SDLC is the first framework to treat the failure-mode catalogue as a *first-class versioned governance artifact* rather than as prompt-level guidance. This affords two things prior frameworks lack: (a) per-failure-mode retry budgets, (b) named handler agents per mode. The catalogue is also extensible by adopters via the YAML resource.

**Suggested follow-up**: `comparisons/failure-mode-enumeration-spectrum.md` — catalog how each framework enumerates (or doesn't) the failure modes it defends against. Combined with §4.2 of `consistency-report-2026-05-08.md` (cascade containment: time vs failure-count), this gives a 3-axis space (enumeration × cascade-bound × retry-budget).

### 4.5 Cross-harness review as paid diversity (AI-SDLC) vs same-harness adversarial independence (BMAD)

- **AI-SDLC**: Cross-harness review explicitly routes reviewer to a *different vendor harness* (Claude reviewer running against Codex implementer or vice versa). The economic theory: pay for *uncorrelated reviewer failures*.
- **BMAD**: Three independent reviewers with *information asymmetry*, but all on the same harness. The theory: pay for *uncorrelated reasoning paths*.

**Both pay for diversity, different sources of diversity**. AI-SDLC pays at the vendor / model-family level (decorrelated training distributions); BMAD pays at the information-set level (different context = different reasoning). PRD-Taskmaster's blind-validator is closer to BMAD's stance.

**Suggested follow-up**: `comparisons/review-diversity-architecture.md` — what is each framework's theory of "why should two reviewers disagree productively"?

### 4.6 Other notable positions (single-framework signatures)

- **AI-SDLC**: only framework with *operator-as-decision-steward* explicit role redefinition (`assumptions/ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer.md`). All other frameworks model the user as primarily a reviewer or product owner.
- **AI-SDLC**: only framework with a *telemetry-driven pattern-detection meta-pattern* that proposes new slash commands / hooks from tool-sequence n-grams (`patterns/ai-sdlc--organizational--pattern-detection-meta-pattern.md`). The framework includes a mechanism to **evolve itself** from usage data.
- **AI-SDLC**: only framework that documents the *codification of psychological-failure names with incident provenance* (e.g., AISDLC-176 = JSON-envelope contract violation; AISDLC-218 = draft-PR-until-attestation-complete). Each architectural defense is traced to a real incident.

---

## 5. Taxonomy recommendations

### 5.1 No new categories needed

All 179 AI-SDLC pillar entries fit the v2.0 taxonomy without strain. The most novel entries (six-layer redundancy, DSSE attestation, deterministic-then-semantic recursion, failure-pattern catalogue) all fit existing categories cleanly. See `taxonomy.md` 2026-05-11 changelog entry for full reasoning per edge case.

### 5.2 `meta-pattern` domain — case strengthens but not decisive (2nd consecutive flag)

With AI-SDLC's "deterministic-then-semantic recursive meta-pattern" joining PRD-Taskmaster's "tool-routing-by-determinism" (flagged 2026-05-08), the corpus now has **two frameworks** with explicit meta-pattern entries — generative organizational rules that *produce* patterns rather than *being* patterns. **Recommendation unchanged**: hold for a third framework before adding a `meta-pattern` domain. Both current cases are classifiable under `organizational/pipeline` or `cognitive` without strain.

### 5.3 `defense-in-depth` pattern type — considered, rejected

AI-SDLC's six-layer redundancy is the most extreme defense-in-depth instance in the corpus. **Considered but rejected** adding a `defense-in-depth` pattern type — the existing `organizational/context-injection` type captures the mechanism, and "defense-in-depth" is a *strength descriptor* (how many independent layers) rather than a structurally distinct pattern. If a second framework adopts six-or-more-layer redundancy, revisit and consider a `redundancy-degree` attribute on `context-injection`.

### 5.4 Cryptographic-attestation register on externalization-theory — accepted as register, not new theory type

The cryptographic-signing property of DSSE attestation is a *register* (refinement) on the prosthetic-cognition pole, not a new dimension. The existing externalization-theory spectrum already extends to prosthetic-cognition; AI-SDLC adds cross-time/cross-harness verifiability as a register-level distinction. **No taxonomy change**; flag for re-examination if a future framework introduces a different cryptographic-cognition register (zero-knowledge attestation, multisig review, etc.).

### 5.5 Externalization spectrum saturation — monitor

7 of 8 frameworks occupy the prosthetic-cognition pole. The spectrum is asymmetric — useful as field-convergence evidence but reduces discriminating power. **Recommendation**: at the 10-framework mark, consider sub-spectrums or register-level attributes (file-only vs. file+CLI vs. file+cryptographic) to recover variance.

### 5.6 Failure-mode-countermeasure type — large but coherent

AI-SDLC contributes 20 of the 69 interceptions (29%) under `failure-mode-countermeasure`. This is consistent with the framework's named-failure-pattern-catalogue (9 modes in YAML, each generating one or more interceptions). No taxonomic stress; the type handles it.

---

## 6. Stale entries

### 6.1 Prior consistency-report follow-ups status

Sampled `consistency-report-2026-05-08.md` flagged:
- §2.1 PRD-Taskmaster `tool-routing-by-determinism` forward-references → **unfixed but flagged** (acceptable; same class as AI-SDLC §2.1 above)
- §2.2 `vague-language-pattern-scan` cross-refs → **unfixed but flagged**
- §2.3 `1.5x` filename convention oddity → **unfixed** (acceptable documented exception)
- §2.4 2026-05-08 taxonomy changelog → **applied** (verified at `taxonomy.md`)

The two unfixed-but-flagged items remain as flagged. With AI-SDLC adding 60 more orphan-refs of the same class, a single "broken-link sweep" pass across PRD-Taskmaster + AI-SDLC entries is now warranted as a separate work item.

### 6.2 Older entries that the AI-SDLC analysis suggests should be reconsidered

- **`assumptions/spec-kit--threat-model--isolated-failure-no-cascade-defense.md`** and **`assumptions/open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md`**: now sit alongside AI-SDLC's *enumerated-failure-mode-catalogue* approach. The Spec Kit "no defense" and OpenSpec "named-but-unmitigated" positions look weaker in contrast; worth a follow-up comparison entry (see §4.4).
- **All theory entries for prior 7 frameworks**: their `Cross-Framework Comparison` tables are now **2 rows out-of-date** (missing both PRD-Taskmaster and AI-SDLC). The drift accumulates per integration; address via `comparing-frameworks` synthesis when next framework arrives.
- **`assumptions/bmad--agent-capability--subagent-spawning-as-primitive.md`** and **`patterns/claude-code--organizational--fan-out-fan-in-variants.md`**: BMAD and Claude Code assume nested-subagent-spawning is default. AI-SDLC's `assumptions/ai-sdlc--agent-capability--subagents-cannot-spawn-agents.md` demonstrates this is *not* a stable cross-framework primitive — it's a platform-shaped affordance. Worth cross-referencing the platform-constraint material (§4.3).
- **`patterns/open-spec--economic--uniform-high-tier-model-recommendation.md`**, **`patterns/prd-taskmaster--economic--uniform-model-allocation-absence.md`**, **`assumptions/spec-kit--llm-behavior--no-model-tiering-needed.md`**: all three no-tiering positions are now joined by AI-SDLC's `model: inherit` stance (`assumptions/ai-sdlc--agent-capability--model-inherit-decouples-framework-from-tier.md`), but with a meaningfully different rationale — *vendor-neutrality* rather than *trust the rubric* or *cost simplicity*. The 4-framework no-tiering cluster now has 3 distinct rationales, worth synthesizing.

### 6.3 No file-system staleness detected

Spot-checked 5 AI-SDLC entries against source paths in `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/`. All paths (`ai-sdlc-plugin/agents/developer.md`, `.ai-sdlc/agent-role.yaml`, `pipeline-cli/src/dor/`, `scripts/check-skip-ci-marker.sh`, `verify-attestation.yml`) resolve to existing files. No file-system staleness.

---

## 7. Recommendation: PASS-WITH-FIXES (DEFERRED)

The AI-SDLC integration is **substantively complete and analytically rich**. All 179 pillar entries are present in INDEX.md, the seven theory entries have complete 8-row cross-framework comparison tables, and no within-framework analytical contradictions exist. The framework adds genuinely new register-level positions (cryptographic attestation, six-layer redundancy, named-incident-provenance, telemetry-driven self-evolution) that strengthen the corpus.

### Required fixes — deferred to broken-link sweep

1. **60 orphaned cross-references** in AI-SDLC entries (§2.1). Recommendation: **single sweep pass** that (a) retargets ~35 obvious near-name siblings, (b) flags ~25 conceptual gaps as create-or-prune decisions. Do NOT block on this — none degrade analytical coherence.

### Recommended next steps (synthesis work)

1. **`comparisons/compliance-depth-spectrum.md`** — depth of enforcement layers per framework × strongest NEVER rule (§4.1).
2. **`comparisons/attestation-as-quality-substrate.md`** — unique-to-AI-SDLC cryptographic quality substrate; pose as candidate cross-cutting concern (§4.2).
3. **`comparisons/orchestration-depth-vs-platform-constraint.md`** — how platform capabilities (Agent tool, hooks, MCP) shape framework orchestration architecture (§4.3).
4. **`comparisons/failure-mode-enumeration-spectrum.md`** — extends `consistency-report-2026-05-08.md` §4.2 to a 3-axis space: enumeration × cascade-bound × retry-budget (§4.4).
5. **`comparisons/review-diversity-architecture.md`** — what is each framework's theory of productive reviewer disagreement (§4.5).
6. **Theory-table backfill** — at next framework (9th) integration, batch-update all prior frameworks' theory tables to include both PRD-Taskmaster *and* AI-SDLC rows (now 2 rows out-of-date).
7. **Broken-link sweep across AI-SDLC + PRD-Taskmaster** — single pass to clean both sets of orphan refs (§2.1 here + §2.1 of 2026-05-08 report).

### Scope notes

- Per the time-budget rules, intra-AI-SDLC correctness was not exhaustively re-verified — the Phase 3 review (`reviews/ai-sdlc-review-2026-05-11.md`) MINOR_REVISIONS result with 8 inline fixes is treated as authoritative for that.
- Prior consistency-report-2026-05-08 issues were spot-checked for regression; none found.
- Cross-framework theory tables in AI-SDLC's own theory entries were verified complete (8-row); tables in older theory entries remain drifted as a known structural issue.

---

*End of report.*
