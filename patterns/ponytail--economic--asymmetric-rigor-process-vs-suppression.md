# Pattern: Asymmetric Rigor — Near-Zero on Process, Heavy on Suppression + Self-QA

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: asymmetric-rigor / effort-allocation
- **Rigidity**: emergent (the asymmetry is structural across the whole framework)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/ponytail.md (structural evidence) + skills/ponytail/SKILL.md
- **Lines**: framework report 15, 105, 189-190; SKILL.md whole
- **Quote** (from the framework report, summarizing the structural asymmetry):
> It is not an SDLC orchestrator: it adds no phases, gates, or workflow stages. Instead it injects a single persona ... plus a six-rung decision ladder ... Its entire purpose is to **reduce output**.

### Additional Occurrences
- `README.md:179-180` (FAQ): "**Does it need a config file?** No." — near-zero configuration/process spend.
- Framework report 105: "**No multi-agent / persona sub-agent architecture exists.** Ponytail is single-agent." — zero orchestration spend.
- Framework report 181-188 (Quality Assurance Model): "Unusually for a constraint framework, ponytail ships a multi-layer QA apparatus aimed largely at **its own ruleset**" — drift guard, behavior gates, correctness+LOC gates, 8 unit tests.
- `scripts/check-rule-copies.js:42-48`: heavy effort on byte-comparing 5 thin copies and asserting 5 rule invariants — rigor spent on the framework's *own* prose consistency.
- `skills/ponytail/SKILL.md:76-92`: heavy, carefully-worded effort on the suppression carve-outs (what NOT to suppress).
- `benchmarks/` (entire dir): a 3×3×5 benchmark, behavior gates, correctness graders — heavy rigor on proving the framework's claims, not on the user's workflow.

## Pattern Description

Ponytail's rigor budget is starkly asymmetric. It spends **almost nothing** on the things SDLC frameworks lavish effort on:
- No phases, no gates, no workflow stages (it adds no process).
- No multi-agent orchestration (single-agent).
- No required config file ("Does it need a config file? No").
- No dense human-approval checkpoints on the user's workflow.

And it spends **heavily** on exactly two things:
1. **Suppression** — the ladder, the rules, the output cap, the carve-outs (`SKILL.md`), refined across four benchmark iterations. The behavioral core is dense and load-bearing.
2. **QA-ing its own ruleset** — the drift guard (byte-compares 5 copies + asserts 5 invariants), behavior gates (3 probes), correctness+LOC gates, 8 unit tests, and a 45-cell benchmark. This is "a multi-layer QA apparatus aimed largely at its own ruleset" (framework report 182).

The asymmetry is the economic signature: where other frameworks invest verification effort in the *user's deliverable workflow*, Ponytail invests it in (a) the suppression instruction itself and (b) proving the suppression instruction works. The user's workflow gets almost no process overhead at all.

## Underlying Theory

The belief: the highest-ROI place to spend rigor is *not* on structuring the user's workflow (which adds latency and ceremony for uncertain benefit) but on (a) getting the suppression instruction exactly right and (b) proving it works. A behavioral constraint that is even slightly miscalibrated either over-suppresses (negligence) or under-suppresses (no effect), so the *instruction* is where correctness matters most — hence the carve-outs are agonized over and the ruleset is byte-protected against drift.

The self-QA emphasis follows from the framework's own thesis: if you claim "less code = cheaper + better," that claim is the product, and it must be defended with measurement (the benchmark) and consistency (the drift guard). The framework spends its rigor where its credibility lives, not where convention says process should go.

## Mechanism

### Structure
| Axis | Spend | Evidence |
|---|---|---|
| Workflow process / phases | ~zero | no phases/gates (report 15) |
| Orchestration / multi-agent | ~zero | single-agent (report 105) |
| Configuration | ~zero | "no config file" (`README.md:179-180`) |
| Human approval checkpoints | minimal | only the `ponytail:` skip-note + escalation |
| Suppression instruction | heavy | ladder + rules + carve-outs, 4 iterations |
| Self-QA (own ruleset) | heavy | drift guard + behavior gates + benchmark + 8 tests |

### Enforcement
- CI runs the drift guard + npm test (`.github/workflows/test.yml`), enforcing the self-QA spend.
- The benchmark is reproducible, enforcing the suppression-proof spend.
- The *absence* of process is enforced by simply not implementing it.

### Variations
- The four one-shot report skills (review/audit/debt/help) are the only "process" elements, and they are read-only reports, not workflow stages — minimal process even there.

## Cross-References

### Relies On Assumptions
- Process/orchestration is low-ROI for the over-building failure mode; the instruction is high-ROI.
- A behavioral constraint's correctness depends on getting the carve-outs exactly right.
- The framework's credibility depends on proving its claims (hence self-QA).

### Protected By Interceptions
- The carve-out list (`SKILL.md:76-92`) is itself the rigor spent on suppression-correctness.
- The drift-guard invariants protect the suppression instruction from erosion.

### Composes With Patterns
- `ponytail--economic--self-qa-investment.md` (the self-QA half of the asymmetry)
- `ponytail--economic--trust-gradient-automation-boundary.md` (minimal process = minimal checkpoints)
- `ponytail--economic--cheapest-token-is-the-uncreated-one.md` (the bet that justifies the asymmetry)

### Instances Across Frameworks
- **BMAD** (`bmad--economic--asymmetric-validation-rigor.md`), **Open-Spec** (`open-spec--economic--asymmetric-rigor-schema-over-process.md`), **Claude Code** (`claude-code--economic--asymmetric-rigor-in-git-operations.md`) all show asymmetric rigor — but they spend their heavy rigor on *validation of the user's deliverable*. Ponytail is distinctive: it spends almost nothing on the user's workflow and concentrates rigor on the suppression *instruction* and on *self-QA of its own ruleset*. The asymmetry is inverted relative to SDLC frameworks.

### Theory Linkage
Directly serves the suppression theory: if the highest-value intervention is suppression (not elaboration), then the highest-value place to spend rigor is on the suppression instruction and on proving it — not on building process scaffolding the framework's whole thesis says is waste.

## Economic Attributes
- **Cost Tier**: variable — near-zero on process/orchestration/config; high (one-time, author-borne) on the suppression ruleset and self-QA apparatus.
- **When to Skip**: The user never pays the self-QA cost (author-borne); they never pay process cost (none exists). There is nothing for the user to skip — the asymmetry is baked in.
- **Tradeoff**: By spending nothing on process, the framework forgoes the coordination/safety benefits process provides (no enforced review stages, no orchestrated sub-agents) — betting those are unnecessary for a single in-context constraint. By spending heavily on suppression-correctness and self-QA, it buys a precisely-calibrated, credibly-proven constraint. The risk: the constraint must be near-perfect because nothing downstream catches its mistakes — which is exactly why the carve-outs and verification floors exist.
