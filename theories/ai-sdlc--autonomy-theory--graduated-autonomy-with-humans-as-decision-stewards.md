# Theory: Graduated Autonomy with Humans as Decision Stewards

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: autonomy-theory
- **Spectrum Position**: graduated-autonomy with explicit *decision-steward floor* — quantitatively-promoted autonomy with asymmetric demotion cooldowns, but with humans-only-merge and operator-frontloaded-decisions as non-negotiable persistent gates that no autonomy level can override

## The Theory

AI-SDLC holds that agent autonomy is *earned, measured, and revocable on asymmetric timescales* — and that even at maximum earned autonomy, the human role is not eliminated but *repositioned*. The autonomy ledger (RFC-0008) tracks autonomy per task type with quantitative promotion criteria (≥10 tasks completed, ≥0.95 reviewer-approval rate, 1.0 test-pass rate) and asymmetric demotion cooldowns (7-day cooldown after a test-fail, 30-day cooldown after a security-finding) — the latency is calibrated to the *severity* of the failure that triggered demotion, not to a uniform clock. But the framework's distinctive move is that even at peak autonomy, humans retain three non-negotiable roles: humans-only-merge (no autonomy level allows the agent to merge), operator-as-decision-steward upstream of the DoR gate, and operator-overrides-as-first-class-signals throughout. The operator is therefore not deprecated as autonomy grows; the operator role is *redesigned* — repositioned from "code reviewer" (which the cryptographically-attested multi-reviewer pipeline replaces) to "decision steward" (which the DoR gate amplifies). This shape is unique: most graduated-autonomy frameworks aim for eventual full delegation; AI-SDLC explicitly preserves a permanent human decision-steward layer even at autonomy ceiling, because the framework's cost-asymmetry argument predicts that the decision-steward role *grows in value as the agent grows more autonomous*.

## Spectrum Positioning

### The Spectrum

- `constant-oversight` ←——————→ `graduated-autonomy`
  - `constant-oversight`: every agent action is gated by human approval; the agent operates within tight checkpoints.
  - `graduated-autonomy`: agents earn the right to operate without per-action oversight through demonstrated reliability; autonomy is a function of demonstrated competence.

### This Framework's Position

**Graduated-autonomy with persistent decision-steward gates.** AI-SDLC sits firmly toward graduated-autonomy on the operational axis (agents implement, review, rebase, push, open PRs without per-action oversight) but maintains an architectural ceiling that no autonomy level removes.

Evidence (graduated):

1. **Autonomy ledger with quantitative promotion criteria.** `ai-sdlc--organizational--autonomy-ledger-with-promotion-criteria` + `ai-sdlc--economic--earned-autonomy-ledger` — promotion requires ≥10 tasks, ≥0.95 reviewer-approval rate, 1.0 test-pass rate. Autonomy is *measured*.

2. **Asymmetric demotion cooldowns.** Test-fail produces a 7-day cooldown; security-finding produces a 30-day cooldown. Severity-calibrated revocation is part of the autonomy theory's design.

3. **Earned-autonomy via quantitative criteria.** `ai-sdlc--development-workflow--earned-autonomy-via-quantitative-criteria` makes the assumption explicit: trust is *demonstrated*, not granted.

4. **SA-scoring three-layer composite.** `orchestrator/src/sa-scoring/` runs deterministic + structural + LLM scoring layers to admit tasks to autonomous dispatch. Admission is quantified, not policy-set.

5. **Four-mode operator TUI** (RFC-0023): Kanban, blockers, analytics, PRs — the operator can interact at different abstraction levels depending on the agent's earned autonomy state.

Evidence (decision-steward floor):

6. **Humans-only-merge policy.** `ai-sdlc--user-interaction--humans-only-merge-policy` and the six-layer redundancy enforcing `never-merge-prs` — *no autonomy level* permits the agent to merge. This is the floor.

7. **Operator-as-decision-steward role.** `ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer` — the operator's persistent role is upstream decision-making, not downstream review.

8. **DoR gate as persistent decision-checkpoint.** Every task must pass the operator-iterated DoR gate before dispatch, regardless of the agent's autonomy level. The DoR is the decision-steward's primary surface.

9. **Operator overrides as first-class signals.** `ai-sdlc--user-interaction--operator-overrides-are-first-class-signals` — operator interventions are not exceptions; they are *data* feeding back into autonomy calibration.

10. **Remote agents are read-only by design.** `ai-sdlc--threat-model--remote-agents-are-read-only-by-design` — even non-interactive automated agents have hard autonomy ceilings (no write permissions to the repo).

### What the Opposite Would Look Like

A constant-oversight framework (Superpowers) would require human approval at every checkpoint — every plan, every implementation, every review — even after demonstrated reliability. Autonomy would not be earned.

A fully-graduated framework with no decision-steward floor would aim for full agent delegation: once the autonomy ledger crosses some threshold, even merging is delegated. AI-SDLC explicitly rejects this design — the humans-only-merge invariant is permanent.

AI-SDLC sits at *graduated operational autonomy + permanent decision-steward floor*: the agent's *action surface* grows with earned autonomy, but the *decision surface* (upstream framing + final merge) remains human.

## Evidence

### Assumptions Explained

- **[ai-sdlc--development-workflow--earned-autonomy-via-quantitative-criteria](../assumptions/ai-sdlc--development-workflow--earned-autonomy-via-quantitative-criteria.md)** — Trust is measured.
- **[ai-sdlc--user-interaction--humans-only-merge-policy](../assumptions/ai-sdlc--user-interaction--humans-only-merge-policy.md)** — The decision-steward floor.
- **[ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer](../assumptions/ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer.md)** — The repositioned operator role.
- **[ai-sdlc--user-interaction--operator-is-technical-and-runs-pnpm](../assumptions/ai-sdlc--user-interaction--operator-is-technical-and-runs-pnpm.md)** — Operator capability assumption shapes the decision-steward role.
- **[ai-sdlc--user-interaction--operator-overrides-are-first-class-signals](../assumptions/ai-sdlc--user-interaction--operator-overrides-are-first-class-signals.md)** — The bidirectional autonomy-calibration loop.
- **[ai-sdlc--user-interaction--operators-see-everything-via-observability](../assumptions/ai-sdlc--user-interaction--operators-see-everything-via-observability.md)** — Decision stewardship requires full observability.
- **[ai-sdlc--threat-model--remote-agents-are-read-only-by-design](../assumptions/ai-sdlc--threat-model--remote-agents-are-read-only-by-design.md)** — Hard autonomy ceiling for remote agents.
- **[ai-sdlc--user-interaction--frontloaded-decisions-are-cheap](../assumptions/ai-sdlc--user-interaction--frontloaded-decisions-are-cheap.md)** — Cost-asymmetry argument that justifies preserving the upstream decision role.

### Patterns Explained

- **[ai-sdlc--organizational--autonomy-ledger-with-promotion-criteria](../patterns/ai-sdlc--organizational--autonomy-ledger-with-promotion-criteria.md)** — The graduated-autonomy machinery.
- **[ai-sdlc--economic--earned-autonomy-ledger](../patterns/ai-sdlc--economic--earned-autonomy-ledger.md)** — The economic logic of measured autonomy.
- **[ai-sdlc--organizational--admission-filter-chain](../patterns/ai-sdlc--organizational--admission-filter-chain.md)** — 8 filters gate admission; autonomy is multi-criteria.
- **[ai-sdlc--organizational--orchestrator-reconciliation-loop](../patterns/ai-sdlc--organizational--orchestrator-reconciliation-loop.md)** — The autonomous loop that runs within the autonomy envelope.
- **[ai-sdlc--economic--feature-flag-staged-rollout](../patterns/ai-sdlc--economic--feature-flag-staged-rollout.md)** — Even *framework features* roll out under graduated-autonomy logic; the framework eats its own dogfood on staged adoption.
- **[ai-sdlc--economic--dispatchability-filter](../patterns/ai-sdlc--economic--dispatchability-filter.md)** — `dispatchable: false` is the autonomy-shaped frontmatter signal.

### Interceptions Explained

- **[ai-sdlc--behavioral-guardrail--never-merge-prs](../interceptions/ai-sdlc--behavioral-guardrail--never-merge-prs.md)** — The decision-steward-floor's most-quoted invariant.
- **[ai-sdlc--behavioral-guardrail--never-close-prs-or-issues](../interceptions/ai-sdlc--behavioral-guardrail--never-close-prs-or-issues.md)** — Closure decisions remain human.
- **[ai-sdlc--behavioral-guardrail--never-destructive-git](../interceptions/ai-sdlc--behavioral-guardrail--never-destructive-git.md)** — Destructive actions remain human.
- **[ai-sdlc--security-countermeasure--remote-agents-read-only](../interceptions/ai-sdlc--security-countermeasure--remote-agents-read-only.md)** — Hard autonomy ceiling for non-interactive agents.
- **[ai-sdlc--behavioral-guardrail--dispatchable-false-frontmatter-block](../interceptions/ai-sdlc--behavioral-guardrail--dispatchable-false-frontmatter-block.md)** — Holds tasks at the decision-steward layer.
- **[ai-sdlc--priority-override--single-push-owner-policy](../interceptions/ai-sdlc--priority-override--single-push-owner-policy.md)** — Even within autonomy, the *push* action has ownership constraints.

## Explanatory Power

### What This Theory Predicts

1. **The autonomy ledger should grow more granular over time** (more task types tracked separately, more failure categories with distinct cooldowns).
2. **No autonomy level will be added that bypasses the humans-only-merge invariant.** Adopters who request "fully autonomous merge" should be politely refused at the framework level.
3. **The operator TUI should grow richer at the decision-steward surface** (DoR review, blocker triage, analytics) rather than at the action-monitoring surface.
4. **Demotion cooldown asymmetry should expand** — new failure categories will get their own calibrated cooldowns proportional to severity.
5. **Operator-overrides will be tracked as autonomy calibration data**, not noise. The framework should treat operator interventions as signal.
6. **Multi-agent fan-out within the autonomy envelope should be the framework's signature scaling move** — many parallel workers operating within Pattern C worktree isolation, all under the same decision-steward.

### Predictions Confirmed

- The orchestrator's autonomous loop (`pipeline-cli/src/orchestrator/loop.ts`) operates within Pattern C worktree isolation, fanning out workers; the decision-steward sees the aggregate through the TUI.
- Operator overrides flow into the calibration log (`pipeline-cli/src/dor/calibration-log.ts`) and the sa-scoring feedback store.
- The 17 GitHub Actions workflows include several specifically supporting human decision-steward roles (`ai-sdlc-admit.yml`, `ai-sdlc-sa-feedback.yml`, `ai-sdlc-triage.yml`) rather than purely automation.
- The `ai-sdlc-route.yml` workflow exists precisely to route human decisions back into the autonomous pipeline.
- `auto-enable-auto-merge.yml` enables auto-merge *only after* the human decision-steward has approved the PR for merge — not as a replacement for human approval.

### Predictions Not Yet Tested

- **Frameworks that copy AI-SDLC's autonomy ledger without the decision-steward floor should report worse safety incidents** at high autonomy levels. Empirically testable across adopters.
- **The decision-steward role should converge in shape** across AI-SDLC adopter teams — if the role is genuinely structural (not just AI-SDLC project habit), independent teams should arrive at similar operator workflows.
- **Operator over-reach and under-reach should both be observable in telemetry** and both should produce specific named failure modes. The framework predicts that operator-overreach (decision-steward acting as code-reviewer) and operator-underreach (decision-steward failing to engage the DoR gate) are distinct failure classes requiring distinct mitigations.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | graduated-autonomy with decision-steward floor | Autonomy ledger + asymmetric cooldowns + humans-only-merge + operator-as-decision-steward + DoR gate as persistent decision-checkpoint |
| BMAD-METHOD | checkpoint-gated trust with continuous execution | Stage boundaries gate trust; intra-stage continuous execution |
| Claude Code | multidimensional configurable autonomy with hardcoded floor | Three dimensions (depth, breadth, reversibility) tunable; safety floor non-negotiable |
| Get-Shit-Done | strongly graduated-autonomy with 4 deviation rules | Wave-based parallel execution within fresh context; minimal mid-execution oversight |
| Spec Kit | moderate (stage-boundary oversight, intra-stage autonomy) | Constant oversight at stage boundaries; autonomous within stages |
| OpenSpec | graduated autonomy: selection and warn, not halt | CLI-informed readiness loops; humans retain selection authority |
| PRD-Taskmaster | graduated-ladder with cadence-floor | Every-5-tasks USER-TEST cadence as floor; 4-mode autonomy ladder |
| Superpowers | strongly constant-oversight | Constant gate-based human approval at every checkpoint |

AI-SDLC's autonomy theory is *the only one that explicitly redesigns the human role to grow alongside autonomy* — peer graduated-autonomy frameworks treat the human as eventually-removed; AI-SDLC treats the human as *permanently-repositioned upward* from reviewer to decision-steward.

## Interactions With Other Theories

- **Error Theory**: Asymmetric demotion cooldowns reflect the error-theory's named-failures architecture — security-findings (severe) get longer cooldowns than test-fails (recoverable). The autonomy ledger is the long-horizon expression of named-failure tracking.
- **Compliance Theory**: The six-layer redundancy is autonomy-invariant — it applies at every autonomy level. Higher earned autonomy does not relax structural enforcement; it relaxes mid-execution oversight only.
- **Quality Theory**: The DSSE attestation is the quality-theory record that *feeds* the autonomy theory's promotion criteria. Quality history is autonomy currency.
- **Specification Theory**: The DoR gate is the autonomy theory's primary decision-steward surface. The specification theory's structural seam is the autonomy theory's persistent human-gate.
- **Novelty Theory**: Novel tasks get more decision-steward attention upstream (more DoR Stage B iterations); routine tasks dispatch faster. Autonomy is novelty-adaptive at the dispatch boundary.
- **Externalization Theory**: The autonomy ledger, calibration log, sa-scoring exemplar bank, and feedback store are externalized substrates — autonomy state lives in files, not in any agent's context. The autonomy theory works across long horizons because the externalization theory carries the trust history.
