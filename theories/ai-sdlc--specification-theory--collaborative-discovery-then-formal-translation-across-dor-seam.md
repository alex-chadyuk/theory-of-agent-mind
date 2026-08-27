# Theory: Collaborative Discovery Then Formal Translation Across the DoR Seam

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: specification-theory
- **Spectrum Position**: hybrid — strongly collaborative-discovery upstream of the Definition-of-Ready gate; strongly formal-translation downstream of it; the DoR gate is the structural seam between the two modes

## The Theory

AI-SDLC holds that specification is *two qualitatively different activities* sutured together by a single architectural gate. Upstream of the Definition-of-Ready (DoR) pass, the operator and the refinement-reviewer agent iterate collaboratively on open questions — Stage A runs a deterministic regex/link checklist, Stage B routes any unresolved gates to the LLM `refinement-reviewer` for semantic evaluation, and the cycle repeats until both stages return *pass*. Downstream of the DoR pass, the specification is *closed*: the developer agent, code-reviewer, test-reviewer, and security-reviewer execute deterministically against a pre-resolved contract; no further collaborative discovery is permitted, and any new ambiguity must escalate back through the gate. This is the Decision Engine thesis (VISION §1-2): the operator is repositioned as a *decision steward* who frontloads open questions *before dispatch*, because "AI decisions made under uncertainty mid-execution are expensive and often wrong" (the cost-asymmetry argument). The DoR gate is therefore not just a quality gate — it is the *mode-switch* between two specification stances. This shape is distinct from BMAD (collaborative-discovery throughout), Spec Kit (front-loaded formal-translation), and Get-Shit-Done (dream-to-spec collaborative-then-frozen): AI-SDLC alone makes the seam *architectural* and *bidirectional* (operator-overrides bring questions back through the gate; the gate is not one-way).

## Spectrum Positioning

### The Spectrum

- `collaborative-discovery` ←——————→ `formal-translation`
  - `collaborative-discovery`: specification emerges through iterative dialog; intent is co-discovered with the operator. The agent asks questions, surfaces ambiguity, proposes options.
  - `formal-translation`: specification is structurally captured (templates, schemas, RFC-style grammars) and translated mechanically into work. Intent is pre-resolved.

### This Framework's Position

**Hybrid across a structural seam.** The seam is the DoR gate. Each side of the seam is *strongly* committed to its mode.

Evidence (upstream — collaborative-discovery):

1. **Definition-of-Ready two-stage gate.** `ai-sdlc--organizational--definition-of-ready-two-stage-gate` (RFC-0011): Stage A is deterministic (regex + link + frontmatter checks); Stage B is the `refinement-reviewer` LLM evaluating scope-bounded and done-state-describable gates. The iteration continues until both stages pass.

2. **DoR gate refuses dispatch and demands clarification.** `ai-sdlc--attention-director--dor-gate-needs-clarification-refusal` — when Stage B detects an open question, the framework's response is to refuse dispatch and route a clarification request to the operator, not to ask the developer agent to guess.

3. **Operator-overrides as first-class signals.** `ai-sdlc--user-interaction--operator-overrides-are-first-class-signals` — the framework treats operator overrides as discovery signals (not noise) and feeds them back into the DoR calibration log.

4. **Frontloaded decisions as central thesis.** `ai-sdlc--user-interaction--frontloaded-decisions-are-cheap` + `ai-sdlc--economic--frontloaded-decisions-as-central-thesis` make the cost-asymmetry argument explicit: cheap-now-vs-expensive-later is the economic justification for upstream collaborative-discovery.

5. **DoR ingress claude / shadow mode / calibration corpus.** `pipeline-cli/src/dor/ingress-claude.ts` + `shadow-mode.ts` + `dor-corpus/` — the DoR is itself iteratively calibrated against a corpus of decisions, treating specification quality as a learnable, empirically-tuned property.

Evidence (downstream — formal-translation):

6. **Step contracts as typed functions.** `ai-sdlc--organizational--step-contracts-as-typed-functions` — each of the 14 pipeline steps has a typed input/output contract. Once DoR passes, the pipeline executes a typed-function composition.

7. **Artifact cascade issue-to-PR.** `ai-sdlc--organizational--artifact-cascade-issue-to-pr` documents the 12-step derived-artefact cascade. Each artifact has a JSON schema; producers and consumers are fixed. Once the specification enters the cascade, translation is mechanical.

8. **Declarative governance as YAML resource.** `ai-sdlc--organizational--declarative-governance-as-yaml-resource` — every governance object is a schema-validated YAML resource (`apiVersion`, `kind`, `metadata`, `spec`). Specifications take the form of schema-constrained structured data downstream.

9. **JSON envelope contract.** `ai-sdlc--behavioral--json-envelope-contract` — agent returns are structurally enforced; specification of *agent output* is itself a formal contract.

10. **RFC corpus + spec conformance cascade.** `ai-sdlc--organizational--rfc-spec-conformance-cascade` — 30+ RFCs (RFC-0001 through RFC-0033) define the framework's downstream specification grammar. Adopters must pass the conformance suite.

### What the Opposite Would Look Like

A purely collaborative-discovery framework (BMAD, partial Superpowers) would have *no* mode-switch — the agent and operator continue dialog throughout implementation; questions surface inline as the work progresses; specification is never closed.

A purely formal-translation framework (Spec Kit, OpenSpec) would have *no* meaningful upstream collaborative phase — the operator drops a template-shaped spec into the pipeline and the agents execute; ambiguity is either translated into recommendation-with-defaults (Spec Kit) or buffered into an `explore` workflow (OpenSpec) but never iterated into formal closure via a gate.

AI-SDLC's distinctiveness is the *structural seam*: a single architectural gate switches modes, and the framework optimizes each side for its respective stance.

## Evidence

### Assumptions Explained

- **[ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty](../assumptions/ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty.md)** — The justification for the upstream collaborative-discovery phase: agents must not execute under unresolved uncertainty.
- **[ai-sdlc--user-interaction--frontloaded-decisions-are-cheap](../assumptions/ai-sdlc--user-interaction--frontloaded-decisions-are-cheap.md)** — The cost-asymmetry argument that motivates frontloading.
- **[ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer](../assumptions/ai-sdlc--user-interaction--operator-is-decision-steward-not-reviewer.md)** — The operator role is *redesigned* as the upstream collaborative party.
- **[ai-sdlc--user-interaction--operator-overrides-are-first-class-signals](../assumptions/ai-sdlc--user-interaction--operator-overrides-are-first-class-signals.md)** — The bidirectional seam: operator overrides flow back through the gate.
- **[ai-sdlc--llm-behavior--low-confidence-must-escalate](../assumptions/ai-sdlc--llm-behavior--low-confidence-must-escalate.md)** — Downstream ambiguity must route back upstream rather than be resolved in-flight.
- **[ai-sdlc--agent-capability--non-dispatchable-tasks-are-flagged-by-frontmatter](../assumptions/ai-sdlc--agent-capability--non-dispatchable-tasks-are-flagged-by-frontmatter.md)** — `dispatchable: false` frontmatter holds tasks upstream of the gate.

### Patterns Explained

- **[ai-sdlc--organizational--definition-of-ready-two-stage-gate](../patterns/ai-sdlc--organizational--definition-of-ready-two-stage-gate.md)** — *The* architectural seam.
- **[ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first](../patterns/ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first.md)** — Even the gate itself has a deterministic-first inner structure.
- **[ai-sdlc--economic--frontloaded-decisions-as-central-thesis](../patterns/ai-sdlc--economic--frontloaded-decisions-as-central-thesis.md)** — The economic logic for the upstream phase.
- **[ai-sdlc--organizational--step-contracts-as-typed-functions](../patterns/ai-sdlc--organizational--step-contracts-as-typed-functions.md)** — Downstream formal-translation infrastructure.
- **[ai-sdlc--organizational--artifact-cascade-issue-to-pr](../patterns/ai-sdlc--organizational--artifact-cascade-issue-to-pr.md)** — Downstream mechanical cascade.
- **[ai-sdlc--organizational--rfc-spec-conformance-cascade](../patterns/ai-sdlc--organizational--rfc-spec-conformance-cascade.md)** — Formal-translation grammar enforced cross-implementation.
- **[ai-sdlc--organizational--admission-filter-chain](../patterns/ai-sdlc--organizational--admission-filter-chain.md)** — 8 filters gate admission to the dispatch pool; the gate is multi-criteria.
- **[ai-sdlc--organizational--declarative-governance-as-yaml-resource](../patterns/ai-sdlc--organizational--declarative-governance-as-yaml-resource.md)** — Schema-shaped formal specification of governance.

### Interceptions Explained

- **[ai-sdlc--attention-director--dor-gate-needs-clarification-refusal](../interceptions/ai-sdlc--attention-director--dor-gate-needs-clarification-refusal.md)** — Refusal-to-dispatch is the seam's enforcement mechanism.
- **[ai-sdlc--failure-mode-countermeasure--two-stage-dor-deterministic-then-llm](../interceptions/ai-sdlc--failure-mode-countermeasure--two-stage-dor-deterministic-then-llm.md)** — The two-stage gate's deterministic-first ordering.
- **[ai-sdlc--behavioral-guardrail--dispatchable-false-frontmatter-block](../interceptions/ai-sdlc--behavioral-guardrail--dispatchable-false-frontmatter-block.md)** — Holds tasks upstream until clarification.
- **[ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict](../interceptions/ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict.md)** — Downstream ambiguity must route back upstream.
- **[ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode](../interceptions/ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode.md)** — Bounds the downstream formal-translation execution; if a budget exhausts, the mode-switch back to upstream is triggered.

## Explanatory Power

### What This Theory Predicts

1. **The DoR gate will be the framework's single largest investment after attestation.** Calibration log, shadow mode, ingress-claude, dor-corpus, dor-stats — all support the upstream phase.
2. **Downstream phases will not re-introduce collaborative discovery.** No "ask the operator" mid-implementation; only escalation back through the gate.
3. **Adopters who skip the DoR gate should report dramatically higher mid-execution failure rates** than adopters who use it.
4. **The framework should treat new ambiguity types as DoR gate extensions**, not as new prompt instructions for the developer agent. Predicted: if an `architectural-conflict` failure mode emerges, the response will be a new DoR Stage B check, not a new developer-prompt rule.
5. **The operator role description should drift over time toward "decision steward" framing** and away from "reviewer" framing. Confirmed: VISION §1-2 explicitly repositions the operator.

### Predictions Confirmed

- The DoR subsystem (`pipeline-cli/src/dor/`) is one of the largest internal modules, with stage-a, stage-b, composite, calibration-log, ingress-claude, blast-radius, comment-loop, shadow-mode, secret-redact.
- The `refinement-reviewer` is a dedicated agent specifically for Stage B; the framework gave it its own agent file rather than overloading another reviewer.
- The autonomy ledger's promotion criteria and the orchestrator's `dor-readiness` admission filter both treat DoR-pass as a hard prerequisite.
- The four-mode operator TUI (RFC-0023) explicitly supports the decision-steward role through Kanban, blockers, analytics panes.
- Operator-overrides logged into the calibration log feed back into Stage B tuning — bidirectional seam confirmed.

### Predictions Not Yet Tested

- **DoR pass-rate should correlate negatively with mid-execution escalation rate.** Empirically testable against the orchestrator failure-pattern telemetry — tasks that passed DoR cleanly should produce fewer `ReviewerMajorOrCritical` escalations.
- **Frameworks that copy AI-SDLC's downstream pipeline without the DoR gate should observe worse cost-asymmetry outcomes** (more expensive mid-execution corrections). Testable across adopter implementations.
- **Removing Stage B (LLM semantic) while keeping Stage A (deterministic) should produce more false-pass DoR decisions** than removing Stage A while keeping Stage B (because the deterministic checks catch the cheapest errors). The framework's deterministic-first ordering is empirically rather than philosophically chosen.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | hybrid across structural seam (collaborative upstream / formal downstream) | Two-stage DoR gate + 30+ RFCs + step contracts + JSON envelope + operator-as-decision-steward |
| BMAD-METHOD | center-left, expert-facilitated collaborative discovery throughout | Persona-driven dialog persists into implementation; collaborative discovery is not seamed |
| Claude Code | mode-dependent hybrid (plan mode collaborative; auto mode formal) | User-controlled switching between modes; the seam is user-action, not gate-architectural |
| Get-Shit-Done | dream-to-spec collaborative-then-frozen | Dream → spec pipeline; collaborative upstream; frozen downstream but no two-stage gate |
| Spec Kit | moderate formal-translation with collaborative elements | Recommendation-first questioning; reasonable defaults; no upstream collaborative iteration |
| OpenSpec | mid-spectrum leaning formal-translation with explore buffer | Delta formalism + ADDED/MODIFIED/REMOVED scaffolding; explore as collaborative buffer |
| PRD-Taskmaster | hybrid (bucketed discovery upstream → rubric translation downstream) | 13 questions in 4 buckets → template PRD → 13-check rubric — shape similar to AI-SDLC but without a gate-architectural seam |
| Superpowers | strongly formal-translation with design gates | Formal design + gate-based architecture; minimal upstream collaboration |

AI-SDLC's specification theory is *the only one that makes the discovery-to-translation transition a gate-architectural seam* — peer frameworks either blur the modes (BMAD), use user-action to switch (Claude Code), or run them sequentially without a gate (PRD-Taskmaster, Get-Shit-Done).

## Interactions With Other Theories

- **Error Theory**: The DoR gate is the architectural defense against `agents-amplify-errors-under-uncertainty` — the most-named psychological failure mode is precisely contained by the specification-theory's structural seam.
- **Compliance Theory**: The DoR gate is itself one of the framework's six-layer redundancy patterns (DoR config + deterministic Stage A + LLM Stage B + dispatchability filter + admission-filter chain + frontmatter `dispatchable: false`). Specification compliance is structurally enforced.
- **Quality Theory**: Downstream formal-translation produces the typed contracts that the cryptographically-auditable process can sign over. Without formal-translation downstream, the DSSE envelope would have no stable content-hash target.
- **Autonomy Theory**: The DoR gate is the *operator's primary autonomy lever*: the operator decides what passes the gate, not what gets implemented. Decision stewardship is autonomy upstream + delegation downstream.
- **Novelty Theory**: Novel tasks consume more DoR Stage B effort (more semantic clarification iterations); routine tasks pass Stage A and short-circuit Stage B. The seam itself is novelty-adaptive.
- **Externalization Theory**: The DoR config, calibration log, corpus, and refinement-verdict.v1 schema are all externalized substrates — specification work is prosthetically stored, not in-context.
