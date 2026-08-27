# Pattern: Frontloaded Decisions as Central Economic Thesis

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `VISION.md`
- **Lines**: 26-35
- **Quote**:
> ## 2. The cost-asymmetry argument
>
> The Decision Engine's leverage move is **frontloading the operator's thinking**. The economic argument:
>
> - **Operator decisions made upfront are cheap and (mostly) correct.** The operator has full context, time to think, and access to stakeholders.
> - **AI decisions made under uncertainty mid-execution are expensive and often wrong.** The AI lacks context, has limited reasoning depth per decision, and amplifies errors downstream.
>
> Every "open question" the operator resolves before dispatch is a decision the AI doesn't have to make under pressure (and likely make wrong). This cost asymmetry is the entire game.
>
> The framework's value-add is therefore **not** "AI writes code." It's "AI executes well-specified contracts deterministically." Those are very different products with very different reliability profiles.

### Additional Occurrences

**`VISION.md` lines 14-24** — The Decision Engine flow operationalises the thesis: idea → well-defined issue with open questions → operator iterates on open questions → DoR gate → autonomous pipeline executes the contract → merge. The DoR gate is the structural enforcement of the cost-asymmetry argument: dispatch is blocked until every open question is resolved.

**`spec/rfcs/RFC-0011-definition-of-ready-gate.md` lines 119-125** — Explicit cost comparison: "DoR is *cheap* (one agent pass, one clarification round on average) and **bounded** (the rubric is fixed). PPA is *expensive* (composite scoring across the triad, calibrated against historical adoption signals). Running PPA on an unready issue burns scoring effort on something that will need re-scoring after clarification anyway."

**`VISION.md` lines 95-103** — Anti-patterns rejected explicitly on cost-asymmetry grounds: "AI decides architecture mid-implementation — the cost-asymmetry argument flipped — decisions made under maximum uncertainty"; "Just keep iterating, the AI will figure it out — skips the frontload step; produces unbounded execution cost."

**`.ai-sdlc/dor-config.yaml` line 22** — `evaluationMode: enforce` (flipped from `warn-only` on 2026-05-03). Until enforce flipped, the cost-asymmetry argument was advisory; the flip operationalises it.

## Pattern Description

AI-SDLC's central economic claim is that operator-time spent resolving open questions *before* AI dispatch is structurally cheaper than AI-time spent resolving them *during* execution. The framework therefore invests heavily in the upfront-decision-extraction phase (Definition-of-Ready rubric, seven-gate evaluator, clarification comment loop, two-stage A/B evaluator) and treats every other phase as the deterministic execution of an already-resolved contract.

This is not a vague aspiration: the DoR gate refuses dispatch when its verdict is `needs-clarification`, the rubric has fixed seven gates with explicit Stage A (deterministic, ~100ms, free) and Stage B (LLM, ~30s, ~$0.001-0.005) cost profiles, and the entire downstream pipeline (developer subagent, reviewers, attestation, merge gate) is architected as "execute a pre-resolved contract deterministically." The aspirational target stated in VISION.md is **95% no-intervention** end-to-end pipeline runs — a number that only makes sense if the contract was correctly framed at admission.

## Underlying Theory

The framework treats decision-cost as a function of three variables: **context availability, time-to-think, and access to stakeholders.** Operators score high on all three at issue-authoring time. AI agents score low on all three at execution time (they have only the issue body as context, they reason per-token-budget, they cannot ask the stakeholder). The asymmetry compounds because mid-execution decisions also create downstream cascade — every wrong decision the AI makes under uncertainty generates code, tests, and a PR that must be rolled back.

The cost being spent: operator attention upfront (which the framework explicitly repositions as the operator's *highest-leverage* activity in VISION §3). The cost being saved: AI execution time wasted on wrong contracts, plus the downstream rework when wrong contracts produce wrong PRs. The risk being taken: the operator may *think* they have resolved every open question but miss one — the 5% non-intervention failure case the framework explicitly budgets for and treats as feedback to refine the DoR rubric itself.

## Mechanism

### Structure
1. Idea → issue with explicit `## Open Questions` section
2. Operator iterates on open questions (Slack / GitHub comments / Forge UI)
3. DoR ingress shim invokes `evaluateIssue()` (Stage A → Stage B)
4. Stage A: regex / link-check / structural validation, ~100ms, free
5. Stage B: LLM evaluates only the semantic gates Stage A couldn't decide
6. Verdict `admit` ⇒ pipeline dispatches; `needs-clarification` ⇒ clarification comment posted, dispatch refused
7. After admission, the AI never re-decides framing — only executes

### Enforcement
- `.ai-sdlc/dor-config.yaml` `evaluationMode: enforce` — refuses dispatch on needs-clarification verdicts
- DoR is a chain admission filter (`pipeline-cli/src/orchestrator/filters/dor-readiness.ts`)
- Per-gate severity is `block` by default — any failing gate refuses admission
- The seven gates are fixed (RFC-0011 §4.1); adding gates requires an RFC amendment

### Variations
- **Engineering-authored issues** pass through the same rubric as PM-authored issues (RFC-0011 §2.4 — uniform application is a load-bearing design choice to prevent self-certification bias)
- **Auto-pass shortcuts** (`pipeline-cli/src/dor/auto-pass.ts`) skip subsets of gates for known-shape inputs (e.g., signal-pipeline-generated issues skip gates 1/4/5/6 — see related pattern `dor-auto-pass-diminishing-returns`)
- **`requiresDocs: []` lifecycle** allows the thesis to ship in stages: Phase 1 ships schemas only, later phases add evaluators

## Cross-References

### Relies On Assumptions
- Operator attention is scarce but has high decision-quality per minute
- AI agents under uncertainty produce expensive downstream errors
- "Well-framed" is a property of the issue, not the agent — i.e., framing quality is testable independently of execution
- Most issue defects are at admission, not at code-writing time

### Protected By Interceptions
- DoR Stage A's structural regex/link checks (catch markers, broken refs)
- DoR Stage B's LLM semantic gates (catch ambiguous scope, unstated dependencies)
- `dispatchable: false` frontmatter for issues that are permanently non-LLM-suitable
- The `refinement-reviewer` subagent's "only score what Stage A couldn't decide" contract

### Composes With Patterns
- `ai-sdlc--economic--dor-auto-pass-diminishing-returns` (the corollary: when the answer is obvious, skip even the upfront decision)
- `ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first` (the structural cost-staircase)
- `ai-sdlc--economic--dispatchability-filter` (permanent non-AI-suitability)

### Instances Across Frameworks
- **BMAD**: Similar checkpoint-distribution-asymmetry (planning-dense, implementation-sparse). Both frameworks invest heavily upfront and let execution run. BMAD's frozen-after-approval spec is the analogue of AI-SDLC's admitted DoR verdict.
- **Spec Kit**: Constitution-as-amortized-investment is the same shape — pay once at framing, save many times during execution.
- **PRD-Taskmaster**: front-loaded-spec-investment with two-tier PRD template. AI-SDLC differs in that the upfront work is *interrogative* (open questions to resolve) rather than *declarative* (PRD to write).

### Theory Linkage
This pattern is the keystone of AI-SDLC's **quality-theory** (process-correct via deterministic execution of a pre-resolved contract) and **specification-theory** (formal-translation via the seven-gate rubric). Every other economic choice in the framework — the absence of mid-execution clarification, the heavy DoR investment, the rejection of "AI decides architecture mid-implementation" as an anti-pattern — is downstream of this thesis.

## Economic Attributes
- **Cost Tier**: high (operator attention is the most expensive resource the framework spends, deliberately)
- **When to Skip**: When the issue genuinely has no open questions (auto-pass rules), when the issue is non-dispatchable (operator-only work), or when the framework is in `evaluationMode: warn-only` for calibration phases.
- **Tradeoff**: Gained — bounded AI execution cost, deterministic pipeline output, 95% no-intervention target. Sacrificed — operator's option to "just dispatch and see what happens" (treated as anti-pattern); time-to-first-PR for under-specified ideas; some genuinely emergent work that resists upfront framing (acknowledged as a gap in VISION §5, deferred to future RFC-0026). Risked — operator may *believe* they've resolved every question but miss one; the framework explicitly budgets 5% of pipeline runs to surface this and treats those as feedback to refine the rubric.
