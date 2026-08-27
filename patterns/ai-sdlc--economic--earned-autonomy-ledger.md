# Pattern: Earned-Autonomy Ledger with Promotion / Demotion Criteria

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/autonomy-policy.yaml`
- **Lines**: 1-59
- **Quote**:
> apiVersion: ai-sdlc.io/v1alpha1
> kind: AutonomyPolicy
> metadata:
>   name: dogfood-autonomy
> spec:
>   levels:
>     - level: 0
>       name: Observer
>       description: Read-only access for monitoring and analysis
>       permissions:
>         read: ['**']
>         write: []
>       guardrails:
>         requireApproval: all
>     - level: 1
>       name: Junior
>       description: Read and limited write access with full approval required
>       permissions:
>         read: ['**']
>         write: ['src/**', 'tests/**']
>       guardrails:
>         requireApproval: all
>         maxLinesPerPR: 200
>         blockedPaths: ['.github/workflows/**', '.ai-sdlc/**']
>   promotionCriteria:
>     0-to-1:
>       minimumTasks: 10
>       conditions:
>         - metric: approval-rate
>           operator: '>='
>           threshold: 0.95
>         - metric: test-pass-rate
>           operator: '>='
>           threshold: 1.0
>       requiredApprovals:
>         - maintainer
>   demotionTriggers:
>     - trigger: failed-test
>       action: demote-to-0
>       cooldown: 7d
>     - trigger: security-finding
>       action: demote-to-0
>       cooldown: 30d

### Additional Occurrences

**`spec/autonomy.md` lines 23-27**:
> The progressive autonomy system governs how much independence AI agents have within the development lifecycle. Autonomy is **earned through demonstrated reliability**, not granted by configuration alone. Every agent starts at a minimum [autonomy level](glossary.md#autonomy-level) and advances through quantitative evidence of trustworthiness.

**`spec/autonomy.md` lines 31-105** — Four-level ladder (Observer / Junior / Senior / Lead) with minimum durations: Observer 2 weeks RECOMMENDED, Junior 4 weeks RECOMMENDED.

**`orchestrator/src/sa-scoring/composite.ts` lines 1-30** — RFC-0008 admission composite computing SA-1 and SA-2 across three layers (deterministic, structural, LLM) with phase weights that shift as the system calibrates: 2a shadow (compute but don't use) → 2b blended (0.20/0.80) → 2c calibrating (0.35/0.65) → 3 calibrated (flywheel-driven, w_structural floored at 0.20).

## Pattern Description

AI-SDLC formalises the human-agent boundary as a *graduated* relationship in which agents earn autonomy through demonstrated reliability over time. Each agent starts at Level 0 (Observer — read-only, no writes) and advances through promotion criteria that are stated as quantitative metrics: ≥10 tasks completed, ≥95% approval rate, 100% test-pass rate, plus a maintainer's required approval.

The economic dimension is explicit: at Level 0 every action is gated by human approval (extreme oversight cost, zero autonomy benefit). At Level 1 (Junior) the agent gets write access to `src/**` and `tests/**` with a 200-line-per-PR cap, but every change still requires approval. The framework's design implies further levels (Senior, Lead per `spec/autonomy.md`), each shifting more autonomy to the agent and less observation cost to the human.

Demotion is the reciprocal: a failed test demotes the agent back to Level 0 with a 7-day cooldown; a security finding demotes with a 30-day cooldown. The cooldowns themselves are graduated — security failures cost the agent more autonomy-time than test failures, reflecting the framework's threat model.

The pattern composes with the `sa-scoring/composite.ts` admission composite: SA-1 (soul-alignment-1) and SA-2 are continuously computed against historical evidence and phase-weighted (2a shadow, 2b blended, 2c calibrating, 3 calibrated). The autonomy ledger is the operator-facing surface; the SA scoring is the internal evidence accumulator that informs promotion decisions.

## Underlying Theory

The framework's implicit claim: **trust is too valuable to assign by configuration**. Granting an agent full autonomy on day one is cheap in the short term (no observation overhead) but expensive in expected value (one failure can cost more than the saved oversight). The earned-autonomy model treats observation as an investment: the operator pays observation cost on Level-0 / Level-1 agents in exchange for accumulated evidence of reliability, which then licenses higher-autonomy operation at lower observation cost.

The cost being spent: continuous observation overhead on lower-level agents (`monitoring: continuous` at every level), per-task metric collection (approval-rate, test-pass-rate, security-finding counts), maintainer time for the required-approval promotion gate, the cooldown periods during which the agent cannot earn autonomy back. Plus the implementation cost of the entire `sa-scoring/` subsystem and the AutonomyPolicy resource model.

The cost being saved: at higher levels, fewer per-action approvals; the agent operates within its earned permission envelope without requiring human attention on each step. The asymmetry pays off if the agent reaches high levels — at Level 0 the framework spends 100% oversight for ~0% autonomy; at Level 3 (Lead, per spec) the framework spends near-zero oversight for ~100% autonomy.

The risk being taken: a promoted agent could regress (introduce a bug that the evidence didn't predict). The framework hedges with the demotion triggers — failed test → instant demote-to-0 with 7d cooldown; security finding → 30d cooldown. The cooldown duration is itself a cost-quality choice: shorter cooldowns let the agent re-earn autonomy faster (cheaper but less defensive); longer cooldowns extract more confidence-rebuild evidence (expensive but more defensive).

## Mechanism

### Structure
1. Agent starts at Level 0 (Observer): read-only, no writes
2. Operator runs agent on tasks; each task produces metrics (approval-rate, test-pass-rate)
3. After ≥10 tasks with ≥0.95 approval-rate AND 1.0 test-pass-rate, the agent qualifies for promotion to Level 1
4. Required: maintainer approval (a human gate, not automated)
5. At Level 1: agent gets write access to `src/**`, `tests/**`; 200-LOC-per-PR cap; still requires approval on every change
6. Continued evidence → promotion to Level 2 (Senior), Level 3 (Lead) per spec
7. Any failed test → demote-to-0 with 7d cooldown; security finding → demote-to-0 with 30d cooldown
8. After cooldown, the agent re-enters the promotion path

### Enforcement
- AutonomyPolicy resource is YAML-validated against a JSON Schema
- The orchestrator's `sa-scoring/composite.ts` continuously computes SA scores; phase-gated weights (2a/2b/2c/3) prevent the LLM-judged dimensions from dominating before structural evidence supports them
- `blockedPaths: ['.github/workflows/**', '.ai-sdlc/**']` at Level 1 keeps even promoted agents out of governance-sensitive paths (those require Level 2+ per spec)
- Demotion is automatic on the named triggers, not discretionary

### Variations
- **Pre-promotion phases (2a shadow → 2c calibrating)**: SA scores are computed but unused, then partially used, before being fully incorporated. This is a meta-level earned-autonomy applied to the scoring system itself
- **Cooldown asymmetry**: failed-test (7d) vs. security-finding (30d) — the latter being 4× more autonomy-cost than the former, reflecting the framework's threat model
- **Per-level guardrails**: write-path restrictions, line-count caps, blockedPaths — different at each level

## Cross-References

### Relies On Assumptions
- Past reliability is predictive of future reliability (the central assumption of any earned-autonomy system)
- Quantitative metrics (approval-rate, test-pass-rate) capture the relevant quality dimensions
- The 10-task / 95% / 100% thresholds are well-calibrated for the relevant agents (the framework acknowledges these are configurable per AutonomyPolicy resource)
- Maintainer-approval as the promotion gate is the right balance between automation and human judgment

### Protected By Interceptions
- `monitoring: continuous` at every level (no level has "fire and forget")
- Demotion triggers are automatic (no operator discretion on demote — a failed test demotes)
- `requireApproval: all` at Levels 0 and 1 (the gate-every-action layer that the autonomy ladder is built on)
- Cooldown periods enforce a minimum re-build time before re-promotion

### Composes With Patterns
- `ai-sdlc--economic--dispatchability-filter` (some tasks are *permanently* non-dispatchable regardless of agent autonomy level)
- `ai-sdlc--economic--three-parallel-reviewers-paid-rigor` (the metrics that feed promotion are produced by the review layer)

### Instances Across Frameworks
- **Claude Code**: autonomy-mode-spectrum (default / auto / plan / minimal / worker + security monitor overlay) — similar instinct (graduated autonomy) but configured by operator at session start, not *earned* through evidence over time.
- **PRD-Taskmaster**: four-mode-autonomy-ladder — operator-configured, not evidence-earned.
- **BMAD**: no formal autonomy ledger; trust is implicit in checkpoint placement.
- **Spec Kit**: configurable-automation-boundary — operator-configured per-project.
- AI-SDLC is distinctive in treating autonomy as a *temporal* and *evidence-accumulating* property, not a configuration parameter. The closest peer is the SA-scoring composite's phase progression (2a → 3) which is itself an earned-trust mechanism applied to the scoring system.

### Theory Linkage
This pattern is the keystone of AI-SDLC's **autonomy-theory** — placing the framework firmly on the `graduated-autonomy` end of the spectrum but with a *time-and-evidence* coordinate that most other frameworks lack. The framework's position: the operator-agent boundary is not a fixed line but a *learning curve* that moves with accumulated evidence.

## Economic Attributes
- **Cost Tier**: high (continuous monitoring, per-task metric collection, maintainer time for promotion gates, cooldown enforcement)
- **When to Skip**: Cannot skip the ladder itself (it is the framework's autonomy model). Operators *can* configure the thresholds (lower-trust environments may use 20 tasks / 0.99 approval rate; higher-trust may use 5 tasks / 0.90).
- **Tradeoff**: Gained — agents that demonstrate reliability gradually earn lower-friction operation; the operator's oversight cost decreases as trust accumulates; failures cause structural autonomy loss rather than just remediation cost. Sacrificed — significant implementation complexity (the entire `sa-scoring/` subsystem, the AutonomyPolicy resource model, phase-weighted scoring); operator cognitive overhead to understand the ladder; new agents have a non-trivial ramp-up time before they can operate at useful autonomy. Risked — a metric-gaming agent could earn promotion without genuine reliability; the framework hedges by requiring maintainer approval on promotions, which is the human gate that the metrics cannot subvert.
