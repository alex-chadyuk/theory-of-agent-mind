# Folk Theories of Agent Mind

When designers of a coding-agent framework set out on their design, they have some more or less formed theory of how the code-writing LLM-based harness thinks. Where it repeatedly fails its goals, where it regularly goes of rails. With that theory in mind, they set out to build their design and implement it. 

These theories of how LLM thinks are generally not learned in books: the LLM harnesses are an emerging technology, so not many well-regarded textbooks exist. But we are an intelligent species after all and we can still deal with a novel phenomenon by forming our own ideas about this new thing. We are social, so we share our ideas with others and argue with each other, and form some consensus of what that thing in front of us is. 

Scientists call this consensus a 'folk theory'. Schoolchildren in Minnesota share a folk theory that dancing in front of an open freezer will bring a snow day. If and when we subject these folk theories to empirical tests, they gradually mold into scientific theories.

But a folk theory is better than no theory. Enjoy!

Alex Chadyuk

## What this is

A comparative knowledge base of **how coding-agent frameworks model the mind of the agent they are trying to control.**

Nine agentic software-development frameworks were read at source level and decomposed into four evidence-backed pillars — the **assumptions** they make about LLM agents, the **patterns** they encode, the **interceptions** they fire to stop specific failures, and the **theories** that explain why they are shaped the way they are. Every entry is a standalone Markdown file with primary-source citations (file + line + quote).

Each framework is a falsifiable bet about how LLM agents fail. Superpowers bets on rationalization; Get-Shit-Done bets on context rot; Spec Kit bets on cognitive generation bias; Ponytail bets the agent is its own antagonist and proves it with benchmarks. Laid side by side with citations, those bets become a map of the agentic-failure design space rather than nine competing opinions.

---

## The nine frameworks

| Framework | Version analyzed | Source | Analyzed | Pillar entries |
|---|---|---|---|---|
| [AI-SDLC](frameworks/ai-sdlc.md) | spec `v1alpha1` / plugin 0.8.1 / orchestrator 0.9.0 | `ai-sdlc-framework/ai-sdlc` | 2026-05-11 | **179** |
| [Ponytail](frameworks/ponytail.md) | 4.5.0 | `DietrichGebert/ponytail` | 2026-06-15 | **116** |
| [OpenSpec](frameworks/open-spec.md) | 1.3.1 | `Fission-AI/OpenSpec` | 2026-05-07 | **111** |
| [PRD-Taskmaster](frameworks/prd-taskmaster.md) | 3.0.0 | `anombyte93/prd-taskmaster` | 2026-05-07 | **110** |
| [Claude Code](frameworks/claude-code.md) | 2.1.89 | system prompts extracted from `@anthropic-ai/claude-code` | 2026-04-01 | **105** |
| [BMAD-METHOD](frameworks/bmad.md) | 6.2.2 | `bmad-code-org/BMAD-METHOD` | 2026-03-31 | **100** |
| [Spec Kit](frameworks/spec-kit.md) | 0.4.4.dev0 | `github/spec-kit` | 2026-03-31 | **89** |
| [Get-Shit-Done](frameworks/get-shit-done.md) | 1.30.0 | `gsd-build/get-shit-done` | 2026-03-31 | **68** |
| [Superpowers](frameworks/superpowers.md) | 5.0.6 | `obra/superpowers` | 2026-03-31 | **52** |
| | | | **Total** | **930** |

Entry counts are not quality scores — they track how much *distinct, citable* design surface a framework exposes. AI-SDLC is a whole governance spec plus orchestrator plus plugin; Superpowers is a tight set of skills.

Each `frameworks/<slug>.md` report follows the same six sections: **Metadata**, **Purpose and Philosophy** (including an explicit *Theory of Agent Failure* and *Theory of Agent Success*), **Structure** (full directory inventory), **Key Observations**, **Areas for Deep Analysis**, **Notes and Caveats**.

---

## Repository layout

```
theory-of-agent-mind/
├── INDEX.md               ← master index: every one of the 930 entries, linked and one-line-annotated (~1,050 lines)
├── frameworks/            ← 9 framework reports — the Phase-1 structural read of each source
├── assumptions/           ← 281 entries — what the framework believes about agents/users/threats
├── patterns/              ← 313 entries — the recurring design constructs it encodes
├── interceptions/         ← 273 entries — targeted stops aimed at a named failure mode
├── theories/              ← 63 entries — 9 frameworks × 7 theory spectra (a complete grid)
├── delivery-flows/        ← 7 paired .md + .json reports on the SDLC stages each framework actually encodes
├── comparisons/           ← 2 cross-framework synthesis documents
├── reviews/               ← 6 Phase-3 adversarial reviews of the analysis itself
└── consistency/           ← 4 post-integration audits of KB health
```

---

## The four pillars

### Assumptions — 281 entries

What the framework takes as true without proving it. Each entry states the assumption, argues **why it is an assumption rather than a fact**, and names what breaks if it is false.

| Category | Count | What it captures |
|---|---:|---|
| `llm-behavior` | 80 | How the framework thinks LLMs fail — rationalization, sycophancy, context rot, premature success claims |
| `agent-capability` | 74 | What the agent is assumed able to do — spawn subagents, parse JSON, run shells, judge YAGNI |
| `development-workflow` | 46 | SDLC beliefs baked in — always rebase, TDD is mandatory, coverage floors |
| `user-interaction` | 41 | Who the user is assumed to be — vision-holder, decision steward, product peer |
| `threat-model` | 40 | Adversaries and risks, **including the ones a framework declines to defend against** |

Metadata: `Framework` · `Category` · `Explicitness` · `Strength` · `Date Extracted`.
`Explicitness` ∈ **explicit** (196) / **implicit-structural** (66) / **implicit-absence** (18) — the last being assumptions visible only in what the framework *omits*.
`Strength` ∈ **hard-requirement** (158) / **strong-default** (86) / **background-assumption** (26) / **recommendation** (10).

### Patterns — 313 entries

Recurring design constructs, each with source evidence, the theory underneath it, its mechanism (structure + enforcement + variations), and its economics.

| Domain | Count | What it captures |
|---|---:|---|
| `economic` | 90 | Cost/quality tradeoffs, token budgets, model tiering, what to skip when |
| `organizational` | 78 | Role, artifact, and workflow structure — step files, artifact cascades, gate layering |
| `cognitive` | 76 | How the agent is told to *think* — self-interrogation, deterministic-then-semantic, goal-backward reasoning |
| `behavioral` | 69 | What the agent is told to *do* — read-before-write, rebase-before-push, iteration caps |

Metadata: `Framework` · `Domain` · `Pattern Type` · `Rigidity` · `Date Cataloged`.
`Rigidity` ∈ **mandatory** (183) / **strongly-recommended** (53) / **emergent** (18) — *emergent* patterns were never stated by the framework; they were inferred from repeated structure.
210 pattern entries carry an **Economic Attributes** block (`Cost Tier`, `When to Skip`, `Tradeoff`); cost tiers run **low** (116) / **high** (35) / **medium** (31) / **variable** (14).

### Interceptions — 273 entries

The sharpest pillar: a specific mechanism aimed at a specific predicted failure. Every entry names a **trigger**, a **redirect**, and the **mechanism** that delivers it, then analyses what goes wrong without it, how common the failure is, whether it is model-specific, and where it is weak.

| Type | Count | Shape |
|---|---:|---|
| `behavioral-guardrail` | 67 | Never/always rules — *never `gh pr merge`*, *never `git add -A`*, *never skip tests* |
| `failure-mode-countermeasure` | 60 | Engineered defenses against a named, often incident-numbered, failure |
| `attention-director` | 46 | Forced re-reads and context injections — session-start hooks, mandatory file loads |
| `thought` | 44 | Rationalization rebuttals — *"this is too simple to test"* → pre-written counter |
| `priority-override` | 29 | Conflict resolution — *hook deny beats prompt instruction*, *questions are not consent* |
| `security-countermeasure` | 27 | Sandboxing, data fencing, scope-escalation detection, prompt-injection containment |

Metadata: `Framework` · `Type` · `Target Failure Mode` · `Delivery Mechanism` · `Date Cataloged`.
Delivery is overwhelmingly **prompt-text** (171), then **structural-constraint** (29) and **hook** (13) — with a handful catalogued as **absent**, recording an interception a framework conspicuously does *not* ship.

### Theories — 63 entries

A **complete 9 × 7 grid**: every framework is positioned on all seven spectra, with no gaps.

| Theory | Spectrum |
|---|---|
| `error-theory` | `psychological` ←→ `architectural` |
| `compliance-theory` | `persuasion-based` ←→ `structure-based` |
| `quality-theory` | `process-correct` ←→ `outcome-correct` |
| `specification-theory` | `collaborative-discovery` ←→ `formal-translation` |
| `autonomy-theory` | `constant-oversight` ←→ `graduated-autonomy` |
| `novelty-theory` | `uniform-treatment` ←→ `adaptive-treatment` |
| `externalization-theory` | `cognition-in-context` ←→ `prosthetic-cognition` |

Each entry states the theory, argues its **spectrum position**, describes **what the opposite would look like**, then rolls up the assumptions / patterns / interceptions that serve as evidence, its **explanatory power** (what it predicts), a **cross-framework comparison**, and its **interactions with other theories**.

The grid is where the corpus pays off. Error theory alone spans the full spectrum:

- **Superpowers** — `rationalization-as-primary-threat` (pure psychological: rationalization tables, spirit-vs-letter pre-emption)
- **Get-Shit-Done** — `context-rot-as-primary-threat` (pure architectural: fresh context per agent, degradation curves)
- **Spec Kit** — `cognitive-quality-failure-as-primary-threat` (a third axis entirely: structural correction without persuasion)
- **AI-SDLC** — `named-psychological-failures-architecturally-contained` (names the psychology, refuses the prompt-only defense, routes every named failure into a hook, regex, or signed attestation)
- **Ponytail** — `agent-is-its-own-antagonist-empirically-measured` (benchmarks the failure instead of theorizing it)

---

## Delivery flows

`delivery-flows/` answers a different question: **which SDLC stages does the framework actually encode, and how prescriptively?** Each framework gets a paired human-readable `.md` and machine-readable `.json`, produced by the `analyzing-delivery-flow` skill.

| Framework | Version | Grade | Stages encoded | Stages left silent |
|---|---|---|---:|---:|
| [Superpowers](delivery-flows/superpowers--delivery-flow.md) | 5.0.6 | 4 — delivery-prescriptive | 11 | 8 |
| [Get-Shit-Done](delivery-flows/get-shit-done--delivery-flow.md) | 1.50.0-canary.0 | 4 — delivery-prescriptive | 9 | 6 |
| [BMAD-METHOD](delivery-flows/bmad--delivery-flow.md) | 6.6.0 | 4 — delivery-prescriptive | 10 | 8 |
| [Claude Code](delivery-flows/claude-code--delivery-flow.md) | 2.1.138 | 3 — delivery-oriented | 14 | 5 |
| [PRD-Taskmaster](delivery-flows/prd-taskmaster--delivery-flow.md) | 3.0.0 | 3 — delivery-oriented | 14 | 9 |
| [Spec Kit](delivery-flows/spec-kit--delivery-flow.md) | 0.8.8.dev0 | 3 — delivery-oriented | 9 | 8 |
| [OpenSpec](delivery-flows/open-spec--delivery-flow.md) | 1.3.1 | 3 — delivery-oriented | 6 | 9 |

The grade is argued across four dimensions — **intent clarity**, **stage coverage**, **stance strength**, **transition specificity** — each with citations. The `stages_not_specified` array is deliberate: nearly every framework goes silent at deploy, operate, observability, and incident response.

JSON shape: `metadata` · `delivery_orientation` · `framework_intent` · `encoded_delivery_flow[]` · `stages_not_specified[]` · `caveats`. Each stage carries `expected_behavior` (with `citations`, `is_inference`, `evidence_chain`) and `artifacts[]` tagged `produced` / `consumed`.

Note these were re-run at **later versions** than the pillar analyses (e.g. Claude Code 2.1.138 vs 2.1.89 in `frameworks/`). Versions are stated per file; don't assume they match. **AI-SDLC and Ponytail have no delivery-flow report yet** — 7 of 9.

---

## Entry anatomy

Every pillar entry follows a fixed schema. Section headings are stable enough to grep across the whole corpus.

<table>
<tr><th>Assumption</th><th>Pattern</th><th>Interception</th><th>Theory</th></tr>
<tr valign="top"><td><pre>
Metadata
Source Evidence
The Assumption
Why This Is an Assumption
Implications
Dependencies and Conflicts
</pre></td><td><pre>
Metadata
Source Evidence
Pattern Description
Underlying Theory
Mechanism
Cross-References
Economic Attributes*
</pre></td><td><pre>
Metadata
Source Evidence
The Interception
Failure Mode Analysis
Layering
Effectiveness
Theory Linkage*
</pre></td><td><pre>
Metadata
The Theory
Spectrum Positioning
Evidence
Explanatory Power
Cross-Framework Comparison
Interactions With Other Theories
</pre></td></tr>
</table>

`*` present on 210/313 patterns and 69/273 interceptions.

Typical sizes: assumptions ~666 words, interceptions ~810, patterns ~1,061, theories ~1,568.

**Source Evidence** is non-negotiable — a *Primary Source* with file path, line range, and verbatim quote, plus *Supporting Evidence* / *Additional Occurrences*. Claims without a citation trail get flagged in Phase-3 review.

---

## Conventions

**Filenames** are the primary key and encode the taxonomy:

```
<framework-slug>--<category>--<kebab-title>.md

assumptions/superpowers--llm-behavior--agents-rationalize-under-pressure.md
patterns/ai-sdlc--cognitive--cli-does-math-llm-presents.md
interceptions/claude-code--priority-override--questions-are-not-consent.md
theories/ai-sdlc--error-theory--named-psychological-failures-architecturally-contained.md
delivery-flows/<framework-slug>--delivery-flow.{md,json}
```

Framework slugs: `superpowers` · `get-shit-done` · `spec-kit` · `bmad` · `claude-code` · `open-spec` · `prd-taskmaster` · `ai-sdlc` · `ponytail`.

**Cross-references** use two styles: relative Markdown links between directories (427 of them, `[Title](../patterns/slug.md)`) and backticked bare slugs inside prose (320). Wikilinks (`[[slug]]`) appear once and are not the convention. Every entry ends by pointing outward — *Dependencies and Conflicts*, *Cross-References*, *Layering*, *Interactions With Other Theories* — so the corpus reads as a graph, not a list. Density is ~1.2 outbound refs per entry KB-wide.

**INDEX.md** is the human entry point and mirrors the taxonomy exactly: Frameworks → Delivery Flows → Assumptions (by category) → Patterns (by domain) → Interceptions (by type) → Theories (by type) → Comparisons → Reviews. Coverage is **100%** for all four pillars — every entry is linked exactly once, with a one-line annotation.

---

## Navigating it

Start at [INDEX.md](INDEX.md) if you're reading; use the filesystem if you're querying.

```bash
# Everything one framework believes about LLM failure
ls assumptions/ai-sdlc--llm-behavior--*

# One framework's full theoretical position (7 files, one per spectrum)
ls theories/ponytail--*

# Compare one spectrum across all nine frameworks
ls theories/*--compliance-theory--*

# Every anti-rationalization thought interception in the corpus
ls interceptions/*--thought--*

# Which frameworks defend against prompt injection — and which don't
grep -l 'prompt-injection' assumptions/*--threat-model--* interceptions/*--security-countermeasure--*

# Patterns cheap enough to adopt standalone
grep -l 'Cost Tier\*\*: low' patterns/*.md

# Assumptions inferred from what a framework leaves out
grep -l 'Explicitness\*\*: implicit-absence' assumptions/*.md

# Find where a design idea recurs across frameworks
grep -rl 'worktree' patterns/ | sed 's/.*\///;s/--.*//' | sort -u
```

Useful reading paths:

- **"What is this framework?"** → `frameworks/<slug>.md`, then its 7 theories.
- **"How do these two differ?"** → [comparisons/sp-gsd-bmad-sk-analysis.md](comparisons/sp-gsd-bmad-sk-analysis.md), then the matching theory pairs.
- **"What should I steal?"** → `patterns/` filtered by `Cost Tier: low` and `Rigidity: mandatory`.
- **"What will bite me?"** → `interceptions/*--failure-mode-countermeasure--*` and every `threat-model` assumption.

---

## Methodology

Each framework goes through the same three-phase pipeline, run by dedicated agents against a local source checkout:

**Phase 1 — Structural read.** The `framework-analyzer` agent inventories the source tree and writes `frameworks/<slug>.md`, including the framework's explicit theory of agent failure and success, and where it is prescriptive vs. advisory.

**Phase 2 — Parallel extraction.** Sub-agents mine assumptions, patterns, and interceptions concurrently, each entry citing file + lines + quote. A `theory-extractor` then positions the framework on all seven spectra using the Phase-2 entries as evidence.

**Phase 3 — Adversarial review.** A `synthesis-reviewer` agent independently re-reads the primary sources, scores coverage, and files a report in `reviews/`. Findings are applied inline. Verdicts to date: `PASS`, `PASS WITH NOTES`, `PASS-WITH-FIXES`, `MINOR_REVISIONS` — never a silent pass. Example: the [Ponytail review](reviews/ponytail-review-2026-06-15.md) scored 93% coverage and forced 6 fixes, including merging over-extracted economic entries 21 → 19.

**Integration audit.** After each framework lands, a consistency report in `consistency/` scans for within-framework contradictions, broken references, INDEX coverage, taxonomy compliance, and merge candidates — and explicitly catalogues **cross-framework contradictions as expected payload rather than defects**. The [2026-06-15 report](consistency/consistency-report-2026-06-15.md) is the current baseline: 930 entries, 0 within-framework contradictions, 0 broken links attributable to the new integration, 100% INDEX coverage, 4 cross-framework contradictions catalogued.

Delivery flows run on a separate track via the `analyzing-delivery-flow` skill and `delivery-flow-analyzer` agent, emitting the paired `.md` + `.json`.

The analysis tooling itself lives outside this repository; what is versioned here is the output.

---

## Known gaps and hygiene debt

Tracked openly rather than hidden — most were surfaced by the corpus's own consistency reports.

- **4 dangling slug references.** Backticked cross-references to entries that were planned but never written. All pre-date the Ponytail integration; all sit in `open-spec` entries:
  - `open-spec--threat-model--known-data-loss-cascade-documented-not-mitigated`
  - `open-spec--threat-model--user-content-protection-from-framework`
  - `gsd--threat-model--prompt-injection-defense`
  - `bmad--behavioral-guardrail--never-execute-menu-items-automatically`
- **3 broken INDEX links.** The consistency reports are linked from INDEX.md at repo root (`consistency-report-2026-05-11.md`) but live in `consistency/`. A path prefix, not a missing file.
- **1 unindexed file** — `consistency/consistency-report-2026-05-08.md` is not referenced from INDEX.md.
- **Delivery flows cover 7 of 9** — AI-SDLC and Ponytail are missing.
- **Version drift.** Pillar entries and delivery flows were captured at different times against different upstream versions. All nine frameworks have moved since; entries are snapshots, dated per file.
- **Uneven depth.** Superpowers (52 entries, analyzed 2026-03-28) got a lighter pass than AI-SDLC (179, 2026-05-11) — partly framework surface area, partly a maturing method.
- **Comparison coverage lags.** The main synthesis covers 4 of 9 frameworks; OpenSpec, PRD-Taskmaster, AI-SDLC, Claude Code, and Ponytail are analyzed but not yet folded into a cross-framework comparison document.
- **Ponytail's four contradictions with the other eight** (cost⇄quality inversion, fast-path, single-agent orchestration, process-vs-quality) are catalogued in §2 of the 2026-06-15 consistency report and **intentionally left unresolved** — they are the finding.
- **Single-analyst bias.** Every entry comes from one pipeline with one reviewer per framework. Phase-3 review is adversarial but not independent of the method.

---

## Contributing an entry

If you extend the corpus, match the existing shape:

1. **Cite or don't claim.** Primary source with file path, line range, and verbatim quote. Inference must be labelled as inference.
2. **One entry, one idea.** Splitting is cheap; over-extraction (the same rule counted three times across pillars) is a real review finding.
3. **Use the filename schema** — `<framework-slug>--<category>--<kebab-title>.md` — and an existing category. New categories need a taxonomy note in the next consistency report.
4. **Keep the section headings verbatim.** They are the corpus's query surface.
5. **Link outward.** Name conflicts and dependencies explicitly, including entries that contradict yours.
6. **Update [INDEX.md](INDEX.md)** — one line, in the right section, exactly once. 100% coverage is the standard.
7. **Record absence.** `implicit-absence` assumptions and `absent` interceptions are first-class; what a framework declines to defend against is evidence about its threat model.

---

## Status

Nine frameworks integrated, last on 2026-06-15. `main` carries a single commit. Prose corpus only — nothing to install, build, or run. No license file is present; treat as all-rights-reserved unless the author says otherwise. Quoted source excerpts remain under their upstream projects' licenses.
