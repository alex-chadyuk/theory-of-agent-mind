# Pattern: Feature-Flag Staged Rollout — Experimental → Default-On via Corpus Evidence

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `CLAUDE.md`
- **Lines**: Feature flags section
- **Quote**:
> ## Feature flags
>
> - **`AI_SDLC_DEPS_COMPOSITION`** (RFC-0014): gates the dependency-graph composition layer. Off by default. Truthy values: `1`, `true`, `yes`, `on` (case-insensitive); anything else (including unset) is OFF. ... Phase 5 ships the corpus aggregator (`cli-deps-corpus aggregate`) + operator-override capture (`cli-deps log-override`) + the hybrid promotion runbook at [`docs/operations/deps-composition-promotion.md`](docs/operations/deps-composition-promotion.md) — operators dispatch the default-on flip from there once the corpus or spot-check evidence supports it.
>
> - **`AI_SDLC_AUTONOMOUS_ORCHESTRATOR`** (RFC-0015): gates the autonomous pipeline orchestrator. Off by default. Canonical opt-in value: `experimental` (other truthy values `1`/`true`/`yes`/`on` accepted, case-insensitive). When unset the loop refuses to start. ... Phase 5 ships the corpus aggregator (`cli-orchestrator-corpus aggregate`) + chaos-test harness (`pipeline-cli/src/orchestrator/chaos.test.ts`) + the hybrid promotion runbook at [`docs/operations/orchestrator-promotion.md`](docs/operations/orchestrator-promotion.md) — operators dispatch the default-on flip from there once the corpus or spot-check evidence supports it.

### Additional Occurrences

**`.ai-sdlc/dor-config.yaml` lines 17-22** — DoR's enforce-mode is itself a graduated rollout:
> # Phase 8 (AISDLC-115.9) flipped this from warn-only to enforce on 2026-05-03 via the operator-override path documented in docs/operations/dor-promotion.md (operator judgment based on current evidence; corpus-rigorous path unblocks once enough data accumulates post-AISDLC-161).
> evaluationMode: enforce

**`orchestrator/src/sa-scoring/composite.ts` lines 33-62** — Phase weights graduate through 2a (shadow) → 2b (blended, 0.20/0.80) → 2c (calibrating, 0.35/0.65) → 3 (calibrated, flywheel-driven). Phase 2a explicitly "computes but does not use" — the canonical staged-rollout pattern at the algorithmic layer.

**`docs/operations/*-promotion.md` runbooks** — `dor-promotion.md`, `deps-composition-promotion.md`, `orchestrator-promotion.md`, `tui-promotion.md`, `quality-gate.md` (cutover section) all share the same shape: corpus-rigorous path documented as the canonical promotion route, with operator-override as the experimental-evidence backup.

## Pattern Description

AI-SDLC ships large new subsystems behind feature flags that default to OFF, with explicit phased rollouts ending in a corpus-evidence-justified flip to default-on. The pattern repeats across:

- `AI_SDLC_DEPS_COMPOSITION` (RFC-0014) — dependency-graph composition; Phase 1 ships the surface, Phase 5 ships the corpus aggregator + promotion runbook
- `AI_SDLC_AUTONOMOUS_ORCHESTRATOR` (RFC-0015) — autonomous pipeline orchestrator; Phase 1 ships `cli-orchestrator {start,tick,status}`, Phase 5 ships chaos-test harness + promotion runbook
- `AI_SDLC_TUI` — operator TUI (referenced in framework report)
- `evaluationMode: warn-only → enforce` for the DoR gate (flipped 2026-05-03)
- SA-scoring phases `2a → 2b → 2c → 3` — the scoring composite's own internal staged rollout

Each rollout has the same shape: ship behind a flag (off by default; explicit opt-in value like `experimental` rather than the truthier `1`/`true`), ship a corpus aggregator and chaos-test harness alongside, ship a promotion runbook that documents the corpus-evidence threshold for the default-on flip, allow an operator-override path for cases where the corpus is slow to accumulate but spot-check evidence is sufficient. The promotion is a dispatched operator action, not an automatic rollout — the framework treats the default-on flip as a *decision* that earns visibility through the runbook.

The competing design — "ship features default-on and rely on tests" — was rejected for systems whose failure modes are not well-captured by unit tests (the autonomous orchestrator's behaviour under cascade failures, the dependency-graph composition's effect on dispatch priority, the DoR gate's false-positive rate on real issues). For these systems, the framework prefers to gather corpus evidence (real issue / dispatch / verdict data) before committing.

## Underlying Theory

The framework treats default-on promotion as a *commitment* that should be backed by evidence, not a default state from which features are demoted. The implicit reasoning: defaults are sticky. Once a feature ships default-on, operators rely on it; rolling it back when corpus evidence later reveals a problem is more expensive than gating it from the start.

The cost being spent: implementation overhead of the flag-gating layer; the "corpus aggregator" subsystem that accumulates evidence; the promotion runbook authorship; the operator attention required to dispatch the default-on flip; the staged-flag dual maintenance burden during the off-default period.

The cost being saved: rollback cost when a feature shipped default-on turns out to be problematic. Plus the reputational cost of users finding bugs in features they didn't opt into.

The risk being taken: features may remain experimental indefinitely if corpus evidence never accumulates (the framework hedges with the operator-override path); the staged-rollout overhead may discourage shipping new subsystems entirely. The framework's runbooks explicitly state the corpus-rigorous path as canonical and the operator-override path as exception, which preserves the discipline while leaving an escape hatch.

## Mechanism

### Structure
1. RFC proposes new subsystem with explicit phased rollout plan
2. Phase 1 ships behind a flag (off by default) with a canonical opt-in value (`experimental` for serious subsystems, `1`/`true`/`yes`/`on` for less-strict ones)
3. Phases 2-N ship additional surfaces behind the same flag
4. Final phase ships the corpus aggregator + chaos-test harness + promotion runbook
5. Operator dispatches the default-on flip from the runbook once corpus evidence supports it (or via operator-override path with documented spot-check evidence)
6. The flag remains in code as the back-out switch

### Enforcement
- Flag check at the entry point (e.g., `cli-orchestrator` refuses to start when `AI_SDLC_AUTONOMOUS_ORCHESTRATOR` is unset)
- Promotion runbooks live at canonical `docs/operations/*-promotion.md` paths — operator-discoverable
- Corpus aggregator CLIs (`cli-deps-corpus aggregate`, `cli-orchestrator-corpus aggregate`) are dedicated tools that collect and summarise the evidence
- The flag-check logic is itself tested (e.g., `chaos.test.ts` for the autonomous orchestrator)

### Variations
- **Strict opt-in** (`AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental` — canonical value is literal string, not truthy) for high-blast-radius features
- **Truthy opt-in** (`AI_SDLC_DEPS_COMPOSITION=1`) for lower-blast-radius features
- **Mode flag** (`evaluationMode: warn-only | enforce`) for binary cutovers
- **Phase weights** (SA-scoring 2a / 2b / 2c / 3) for graduated-weighting cutovers where the feature is on-by-default but its influence ramps

## Cross-References

### Relies On Assumptions
- Corpus evidence is a meaningful proxy for production behaviour
- Operator attention is available to dispatch the promotion when the time comes
- The flag-gating overhead is acceptable for the feature's expected lifetime
- Default-on is sticky; rollback is more expensive than gating

### Protected By Interceptions
- Runbooks document the evidence threshold; operators don't dispatch promotion arbitrarily
- Chaos-test harness exercises failure modes that corpus collection alone might miss
- The flag remains in code post-promotion as the back-out mechanism

### Composes With Patterns
- `ai-sdlc--economic--earned-autonomy-ledger` (similar instinct: trust is earned through evidence, applied to subsystems rather than agents)
- `ai-sdlc--economic--frontloaded-decisions-as-central-thesis` (the promotion decision is itself a well-framed operator decision with a runbook as the open-question resolution)

### Instances Across Frameworks
- **OpenSpec**: profile-tunable-workflow-set — similar instinct (opt-in surfaces) but configured by adopter, not staged-toward-default.
- **Spec Kit**: optional-quality-layers — similar opt-in shape.
- **Claude Code**: feature-flag-driven internal rollouts (the framework analysis noted this pattern).
- AI-SDLC is distinctive in formalising the *promotion runbook* as the canonical default-on mechanism — most frameworks rely on time + reputation, AI-SDLC requires explicit operator-dispatched promotion with documented evidence.

### Theory Linkage
This pattern serves the framework's **autonomy-theory** at the *subsystem* level — subsystems earn the right to be on-by-default through accumulated evidence, mirroring how individual agents earn autonomy through accumulated reliability metrics. It also engages **quality-theory** by treating default-on as a quality commitment that requires evidence to support.

## Economic Attributes
- **Cost Tier**: medium (the flag-gating itself is cheap; the corpus aggregators + chaos tests + promotion runbooks are substantial)
- **When to Skip**: For small features with low blast radius, the framework allows simpler `1`/`true`/`yes`/`on` truthy opt-ins without the full corpus apparatus. For binary cutovers (warn-only → enforce), the staged-weight phases (2a/2b/2c) are omitted.
- **Tradeoff**: Gained — confidence in default-on flips; corpus evidence accumulates real-world signal; operators control rollout timing; back-out remains available via the flag. Sacrificed — implementation overhead (flag checks, corpus tools, runbook authorship); features may remain experimental indefinitely if no operator dispatches promotion; the dual-maintenance burden during the off-default period. Risked — operator-override path could be abused to skip evidence accumulation (the runbook discipline counters this).
