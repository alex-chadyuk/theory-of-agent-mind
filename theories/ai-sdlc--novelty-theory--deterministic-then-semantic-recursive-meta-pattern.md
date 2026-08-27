# Theory: Deterministic-Then-Semantic as a Recursive Meta-Pattern

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: novelty-theory
- **Spectrum Position**: strongly adaptive-treatment with a recursive meta-pattern — every subsystem in the framework branches on "is this case mechanically decidable?" and only escalates to semantic LLM reasoning when the deterministic answer is *unavailable*, producing novelty-adaptation at every recursive level rather than as a one-shot front-of-pipeline classifier

## The Theory

AI-SDLC holds that *novelty is not a property of tasks; it is a property of decision points*. Every decision the framework makes — admit a task? pass DoR? auto-resolve a rebase conflict? finalize an attestation? flag a review finding? — runs a two-stage cascade: try the deterministic resolver first (regex, schema check, content-hash compare, conflict-tree mechanical analysis), and only escalate to LLM semantic reasoning when the deterministic stage returns "unknown." This produces adaptive treatment at every recursive level: the DoR gate itself is Stage A (deterministic) → Stage B (LLM semantic); the rebase resolver itself handles 80% mechanical → escalates 20% semantic; the reviewer epistemology itself prefers deterministic-first (CI checks) → semantic-second (LLM review); the cascade verification itself does schema validation → semantic review; the triage scoring itself layers deterministic + structural + LLM. The framework's economic argument is that LLM tokens are the most expensive resource, so the framework spends them *only* on the residual cases that survive deterministic filtering. This is not a single novelty-classifier-at-the-top; it is a *recursive meta-pattern* applied at every level of the architecture. Adaptive treatment is therefore not an explicit branching policy — it is a *design discipline*: every subsystem author asks "can this be decided mechanically?" before introducing an LLM call. The framework's signature adaptive moves (docs-only short-circuit, `dispatchable: false` short-circuit, feature-flag staged rollout, content-hash incremental review skip) are all instances of the same recursive pattern at different scales.

## Spectrum Positioning

### The Spectrum

- `uniform-treatment` ←——————→ `adaptive-treatment`
  - `uniform-treatment`: the same pipeline runs for every task regardless of novelty, complexity, or risk; depth and scrutiny are constant.
  - `adaptive-treatment`: the framework branches based on task properties — novel tasks get more discovery effort, routine tasks short-circuit through cheaper paths, complex tasks escalate to higher-resource handling.

### This Framework's Position

**Strongly adaptive-treatment with recursive deterministic-then-semantic meta-pattern.** AI-SDLC is unusual not because it has *one* adaptive policy (most frameworks do) but because it applies the same adaptive heuristic *recursively* across every subsystem.

Evidence:

1. **Deterministic-then-semantic as recursive meta-pattern.** `ai-sdlc--cognitive--deterministic-then-semantic-recursive-meta-pattern` and `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` codify the recursion. Five distinct subsystems use the same two-stage pattern at different scales.

2. **Docs-only pipeline short-circuit.** `ai-sdlc--economic--docs-only-pipeline-short-circuit` — docs-only changesets bypass the multi-reviewer cascade entirely. The framework detects "this is documentation, not code" via `is-docs-only-changeset.mjs` and synthesises a transient verdict. Different rigor by changeset type.

3. **Dispatchability filter.** `ai-sdlc--economic--dispatchability-filter` + `ai-sdlc--behavioral-guardrail--dispatchable-false-frontmatter-block` — `dispatchable: false` frontmatter holds tasks at the decision-steward layer. Different rigor by task type.

4. **Feature-flag staged rollout.** `ai-sdlc--economic--feature-flag-staged-rollout` — DEPS_COMPOSITION, AUTONOMOUS_ORCHESTRATOR, TUI, DoR enforce-mode all roll out under feature flags with promotion runbooks. Different rigor by *framework-feature maturity*.

5. **DoR Stage A / Stage B.** Stage A regex/link/frontmatter checks resolve the cheap cases; Stage B LLM semantic evaluation handles the residual. Different effort by gate complexity.

6. **Rebase resolver mechanical/semantic split.** `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — 80% of rebase conflicts are mechanically resolvable (CHANGELOG merges, test additions, prettier drift, pnpm-lock); 20% escalate to LLM semantic conflict resolution.

7. **Reviewer epistemology: deterministic-first.** `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` — reviewers must check CI outputs and deterministic signals *before* generating semantic findings.

8. **Incremental review content-hash skip.** `ai-sdlc--behavioral--incremental-review-content-hash-skip` — if a file's `contentHashV4` hasn't changed, its review verdict carries over. Different rigor by *file-state delta*.

9. **CLI does math, LLM presents.** `ai-sdlc--cognitive--cli-does-math-llm-presents` — wherever a computation is deterministic (priority scoring, blast radius, cost projection), the CLI computes; the LLM only presents.

10. **Triage LLM is presenter not judge.** `ai-sdlc--llm-behavior--triage-llm-is-a-presenter-not-a-judge` — even within LLM workflows, the deterministic-then-semantic split appears: the LLM's role is to present scored options, not to judge them.

### What the Opposite Would Look Like

A purely uniform-treatment framework (Superpowers, PRD-Taskmaster) would run the same pipeline for every task regardless of novelty. No docs-only short-circuit; no dispatchability filter; no incremental-skip. Novel and routine work pass through the same effort budget.

A purely-adaptive but non-recursive framework would have one adaptive classifier at the top of the pipeline (e.g., a complexity score) and a uniform downstream pipeline parameterized by that score. AI-SDLC's recursion is distinctive: every decision point branches independently, not via a single top-of-pipeline tag.

## Evidence

### Assumptions Explained

- **[ai-sdlc--agent-capability--deterministic-pipeline-is-cheaper-than-llm-judgment](../assumptions/ai-sdlc--agent-capability--deterministic-pipeline-is-cheaper-than-llm-judgment.md)** — The cost-asymmetry that justifies the deterministic-first preference at every level.
- **[ai-sdlc--agent-capability--agents-can-classify-conflict-mechanical-vs-semantic](../assumptions/ai-sdlc--agent-capability--agents-can-classify-conflict-mechanical-vs-semantic.md)** — Agents can *do the classification* but the framework still prefers mechanical resolution where possible.
- **[ai-sdlc--llm-behavior--triage-llm-is-a-presenter-not-a-judge](../assumptions/ai-sdlc--llm-behavior--triage-llm-is-a-presenter-not-a-judge.md)** — Even where LLMs are present, their role is constrained.
- **[ai-sdlc--agent-capability--rebase-resolver-iteration-cap-bounds-cost](../assumptions/ai-sdlc--agent-capability--rebase-resolver-iteration-cap-bounds-cost.md)** — Semantic escalation has an explicit cost cap (3 attempts).
- **[ai-sdlc--llm-behavior--reviewers-flag-deterministic-issues-without-correction](../assumptions/ai-sdlc--llm-behavior--reviewers-flag-deterministic-issues-without-correction.md)** — Reviewers must defer deterministic findings to deterministic checkers.
- **[ai-sdlc--llm-behavior--low-confidence-must-escalate](../assumptions/ai-sdlc--llm-behavior--low-confidence-must-escalate.md)** — When semantic confidence is low, escalate further (back through the DoR gate or to human decision-steward).

### Patterns Explained

- **[ai-sdlc--cognitive--deterministic-then-semantic-recursive-meta-pattern](../patterns/ai-sdlc--cognitive--deterministic-then-semantic-recursive-meta-pattern.md)** — *The* meta-pattern entry.
- **[ai-sdlc--cognitive--two-stage-deterministic-then-semantic](../patterns/ai-sdlc--cognitive--two-stage-deterministic-then-semantic.md)** — The two-stage pattern at the DoR scale.
- **[ai-sdlc--cognitive--delegate-mechanical-escalate-semantic](../patterns/ai-sdlc--cognitive--delegate-mechanical-escalate-semantic.md)** — The escalation protocol.
- **[ai-sdlc--economic--docs-only-pipeline-short-circuit](../patterns/ai-sdlc--economic--docs-only-pipeline-short-circuit.md)** — Adaptive treatment by changeset type.
- **[ai-sdlc--economic--dispatchability-filter](../patterns/ai-sdlc--economic--dispatchability-filter.md)** — Adaptive treatment by task type.
- **[ai-sdlc--economic--feature-flag-staged-rollout](../patterns/ai-sdlc--economic--feature-flag-staged-rollout.md)** — Adaptive treatment by feature maturity.
- **[ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first](../patterns/ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first.md)** — Recursion at the gate scale.
- **[ai-sdlc--economic--rebase-resolver-three-attempt-cap](../patterns/ai-sdlc--economic--rebase-resolver-three-attempt-cap.md)** — Adaptive treatment by conflict difficulty.
- **[ai-sdlc--behavioral--incremental-review-content-hash-skip](../patterns/ai-sdlc--behavioral--incremental-review-content-hash-skip.md)** — Adaptive treatment by file-state delta.
- **[ai-sdlc--cognitive--cli-does-math-llm-presents](../patterns/ai-sdlc--cognitive--cli-does-math-llm-presents.md)** — Adaptive role-split within every LLM call.
- **[ai-sdlc--organizational--pattern-detection-meta-pattern](../patterns/ai-sdlc--organizational--pattern-detection-meta-pattern.md)** — N-gram detection identifies *new* deterministic opportunities to short-circuit.

### Interceptions Explained

- **[ai-sdlc--failure-mode-countermeasure--two-stage-dor-deterministic-then-llm](../interceptions/ai-sdlc--failure-mode-countermeasure--two-stage-dor-deterministic-then-llm.md)** — The DoR-scale instance.
- **[ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split](../interceptions/ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split.md)** — The rebase-scale instance.
- **[ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap](../interceptions/ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap.md)** — Cost cap on semantic escalation.
- **[ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm](../interceptions/ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm.md)** — Even task-state transitions are deterministic-first.
- **[ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical](../interceptions/ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical.md)** — Attestation signing is deterministic.
- **[ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict](../interceptions/ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict.md)** — The escalation rule from the deterministic to semantic register.
- **[ai-sdlc--thought--theoretically-possible-not-critical](../interceptions/ai-sdlc--thought--theoretically-possible-not-critical.md)** — Reviewer-side adaptive heuristic: don't escalate hypothetical edge cases.

## Explanatory Power

### What This Theory Predicts

1. **Every new feature should arrive with both a deterministic short-circuit and a semantic-escalation path.** Pure-LLM features should be rare; pure-deterministic features should be rare; the typical shape is a two-stage cascade.
2. **Adoption-cost-reduction work should focus on expanding the deterministic stage** (more regex, more schema checks, more content-hash optimizations) before adding new LLM passes.
3. **Pattern detection (`/detect-patterns`) should produce new deterministic short-circuits over time**, not new LLM calls. The pattern-detection engine is the framework's mechanism for *finding new mechanical short-circuits*.
4. **The deterministic-first preference should be enforced as a code-review norm**: PRs proposing new LLM calls should be challenged to justify why the mechanical alternative was inadequate.
5. **Adopters who skip the deterministic layer should report dramatically higher LLM costs** without proportional quality improvement.
6. **Routine task throughput should approach mechanical-only cost** while novel-task cost stays bounded by the 3-attempt iteration cap.

### Predictions Confirmed

- The 14-step pipeline has multiple deterministic short-circuits at each step (Step 00 sweep, Step 01 validate, Step 09 iterate's iteration cap).
- The pattern-detection engine (`/detect-patterns`) explicitly proposes new slash-commands and hooks — i.e., new deterministic surfaces — not new LLM-based prompts.
- `contentHashV4` was added specifically to expand the deterministic-skip surface (incremental review skip).
- The conformance suite tests deterministic properties; semantic conformance is left to adopter judgment.
- Docs-only PRs cost ~$0.03-0.15 versus ~$10-50 for full multi-reviewer cascade — a >100x cost ratio that confirms the adaptive-treatment claim.

### Predictions Not Yet Tested

- **As models get cheaper, the deterministic-then-semantic split should remain in place** even if pure-LLM becomes economically viable — because the recursive pattern is also a *reliability* property (deterministic gates fail deterministically), not just an economic one. Predict: framework will not collapse the split when Claude becomes 10x cheaper.
- **Adopters who try to replace deterministic gates with LLM-judge equivalents** (e.g., "let the LLM decide if the diff is docs-only") should observe more false-positive short-circuits, not fewer.
- **The framework should grow more adaptive layers over time** rather than fewer, contradicting any pressure toward simplification.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | strongly adaptive with recursive meta-pattern | Deterministic-then-semantic at 5+ subsystem scales; docs-only short-circuit; dispatchability filter; content-hash skip; CLI-does-math-LLM-presents |
| BMAD-METHOD | adaptive-treatment with user-directed adaptation | Optional analysis phase; user (not agent) selects depth |
| Claude Code | split-spectrum (uniform safety, adaptive intelligence) | Safety rules uniform; analytical/context operations adaptive |
| Get-Shit-Done | strongly adaptive-treatment by discovery level | Discovery levels (light/medium/deep) tune effort to novelty |
| Spec Kit | moderate uniform-treatment with optional adaptation | One pipeline; tunable quality investment |
| OpenSpec | adaptive treatment via profiles/stance/expanded workflows | Core vs expanded skills; explore stance for ambiguity |
| PRD-Taskmaster | strongly uniform-treatment | Decorative complexity tag; same pipeline for all tasks |
| Superpowers | strongly uniform-treatment | One ritual for all tasks; no novelty branching |

AI-SDLC's novelty theory is *the only one in the corpus that applies adaptive treatment recursively across every subsystem* — peer adaptive frameworks (BMAD, Get-Shit-Done) typically branch once at the top of the pipeline; AI-SDLC branches at every decision point.

## Interactions With Other Theories

- **Error Theory**: The deterministic-then-semantic recursion is the architectural expression of "do not let the agent make decisions the system can make mechanically" — the error theory's distrust of LLM judgment under uncertainty produces the novelty theory's deterministic-first preference.
- **Compliance Theory**: Six-layer redundancy is itself a deterministic-then-semantic application — the structural layers are deterministic gates; the agent-prompt layer is the semantic fallback.
- **Quality Theory**: Adaptive quality investment (docs-only short-circuit pays $0.03 instead of $10) is the quality-theory's economic enabler — quality investment is calibrated to the deterministic-vs-semantic classification.
- **Specification Theory**: The DoR gate is itself a deterministic-then-semantic instance; the specification theory's seam is the most-visible recursive application of the novelty theory's meta-pattern.
- **Autonomy Theory**: SA-scoring (deterministic + structural + LLM) is the autonomy theory's adaptive admission policy. Earned autonomy interacts with novelty: routine tasks get higher autonomy faster than novel tasks.
- **Externalization Theory**: Externalized state (schemas, content hashes, sentinels, attestations) is what makes the deterministic stage possible at every recursive level — the deterministic layer can only check what is externalized.
