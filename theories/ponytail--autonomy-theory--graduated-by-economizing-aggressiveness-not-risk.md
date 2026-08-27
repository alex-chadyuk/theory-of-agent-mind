# Theory: Graduated Autonomy Along an Aggressiveness Axis, Not a Risk Axis — With a Safety Floor

## Metadata
- **Framework**: Ponytail
- **Theory Type**: autonomy-theory
- **Spectrum Position**: graduated autonomy — but graduated along an *economizing-aggressiveness* axis (lite → full → ultra), set by the user up-front, not derived from per-task risk; thin async oversight (a ≤3-line skip-note); hard floor at "never simplify away safety"
- **Date Extracted**: 2026-06-15

## The Theory

Ponytail grants graduated autonomy, but the gradient is unusual: it scales *how aggressively the agent economizes*, not *how risky the action is*. The intensity dial — lite (user decides each economization) → full (agent applies the ladder and surfaces what it skipped) → ultra (agent acts and challenges the requirement) — is a single user-set posture, declared once, that determines how much latitude the agent has to cut. This is orthogonal to action risk: Ponytail never asks "is this action reversible? does it touch shared state?" the way Claude Code does. Its autonomy question is "how hard should I push minimalism, and who decides?" The human-oversight surface is the thinnest in the KB: there are no per-step approval gates, only an asynchronous audit trail — a ≤3-line skip-note plus a greppable `ponytail:` comment per deliberate shortcut — reviewed after the fact, with escalation by exception ("User insists → build it, no re-arguing"). The autonomy has exactly one hard floor: "never simplify away safety" (input validation, data-loss handling, security, accessibility, the one runnable check) applies at *every* level, so even ultra-mode autonomy cannot dial away the safety carve-out. The model: convert a stream of per-step trust decisions into one standing posture, spend almost no human attention, and bound the whole thing below by a non-negotiable safety floor.

## Spectrum Positioning

### The Spectrum
- `constant-oversight` (every action needs approval) ←——————→ `graduated-autonomy` (autonomy scales with configuration/context/risk)

### This Framework's Position

Graduated-autonomy, but on an axis no other KB framework uses. Where Claude Code graduates by *reversibility and blast radius* and PRD-Taskmaster graduates by a cadence floor, Ponytail graduates by *economizing aggressiveness* — a behavioral gain knob, not a risk classifier.

Evidence:

1. **The dial is an aggressiveness axis, set once, not a per-task risk axis.** `intensity-dial-single-axis-gain-control` documents lite/full/ultra as "degrees of how aggressively the same ladder binds." `user-wants-aggressiveness-control` confirms the user sets a standing posture via `/ponytail <level>`, persisted to a flag, surfaced in the statusline — "converting a stream of per-step trust decisions into a single standing posture." There is no notion that "some tasks deserve a cheaper/safer mode"; the mode is the user's, not the task's.

2. **The oversight surface is a thin async audit trail, not approval gates.** `trust-gradient-automation-boundary` documents that "the agent acts first; the human audits the (tiny, structured) record of what was skipped" — a ≤3-line skip-note + the `ponytail:` comment. "It spends the least human attention of any KB framework." Escalation is exception-based and frictionless.

3. **The gradient is the autonomy model, with `lite` shifting *who decides*.** At lite the agent only *names* the lazier option and the human picks (human-in-the-loop on every economization); at full the agent acts and discloses; at ultra it acts and challenges. So the dial controls both *how aggressive* and *who decides* — but never *action risk*.

4. **A hard, non-negotiable safety floor under all levels.** `never-simplify-away-safety-carveout` applies "at every level — even `ultra` cannot dial away safety/validation, so the gain knob has a floor." This is the structural counterpart of Claude Code's hard floor, but it bounds *economizing aggression* rather than *destructive actions*.

5. **Deletion keeps the human fully in the loop.** The review/audit/debt skills "list, never apply" — for the actual *removal* of code, the agent only proposes; the human executes. Autonomy is granted for *building lazily*, withheld for *deleting existing code*.

### What the Opposite Would Look Like

A constant-oversight framework (Superpowers) would gate every significant decision behind explicit human approval — brainstorm, plan, spec, review — with no equivalent of an autonomous "ship the lazy version" move. A *risk-axis* graduated framework (Claude Code) would classify each action by reversibility and blast radius and confirm the irreversible/shared ones, regardless of any user-set mode; its dial would be three independent dimensions (action risk × mode × durable authorization) bounded by a destructive-action floor. Ponytail collapses all of that into one user-set aggressiveness scalar and one safety floor, because per-action risk classification would be machinery the framework's own YAGNI forbids — and because the action it automates (cutting speculative code) is presumed low-risk and recoverable.

## Evidence

### Assumptions Explained

- **[ponytail--user-interaction--user-wants-aggressiveness-control](../assumptions/ponytail--user-interaction--user-wants-aggressiveness-control.md)** — The user wants a single-axis control over *how aggressively* the constraint binds, set up-front, "not binary (lazy or not) but graded." The autonomy axis is aggressiveness, declared once.
- **[ponytail--user-interaction--ship-lazy-surface-override](../assumptions/ponytail--user-interaction--ship-lazy-surface-override.md)** — The trust model: unilateral action + transparency + instant yield. Resolves "agent velocity vs user authority" by acting then surfacing.
- **[ponytail--development-workflow--simplifications-are-reversible-upgradeable](../assumptions/ponytail--development-workflow--simplifications-are-reversible-upgradeable.md)** — Why autonomous economizing is low-risk: a wrong cut is recoverable (the skip-note names the upgrade path), so per-step approval is unnecessary.

### Patterns Explained

- **[ponytail--economic--trust-gradient-automation-boundary](../patterns/ponytail--economic--trust-gradient-automation-boundary.md)** — The autonomy model: a 3-level gradient + a single lightweight checkpoint (skip-note + `ponytail:` comment) + exception-based escalation. "The cheapest approval is the one never solicited."
- **[ponytail--cognitive--intensity-dial-single-axis-gain-control](../patterns/ponytail--cognitive--intensity-dial-single-axis-gain-control.md)** — The aggressiveness axis itself; the dial that the autonomy model rides.
- **[ponytail--economic--read-only-report-skills-apply-nothing](../patterns/ponytail--economic--read-only-report-skills-apply-nothing.md)** — Deletion keeps the human in the loop; the review/audit/debt skills propose, never apply.

### Interceptions Explained

- **[ponytail--priority-override--explicit-ponytail-command-overrides-default](../interceptions/ponytail--priority-override--explicit-ponytail-command-overrides-default.md)** — The user's standing posture overrides the resolved default; autonomy is set by user command.
- **[ponytail--priority-override--mode-resolution-env-config-default](../interceptions/ponytail--priority-override--mode-resolution-env-config-default.md)** — The resolution order (env > config > full) that fixes the autonomy posture before the session.
- **[ponytail--behavioral-guardrail--never-simplify-away-safety-carveout](../interceptions/ponytail--behavioral-guardrail--never-simplify-away-safety-carveout.md)** — The hard floor under all autonomy levels; even ultra cannot autonomously cut safety.
- **[ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing](../interceptions/ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing.md)** — The frictionless override that makes the thin async oversight tenable; escalation costs one sentence.

## Explanatory Power

### What This Theory Predicts

1. **The autonomy control should be a single user-set scalar, not a per-action risk classifier.** No reversibility/blast-radius logic.
2. **The oversight surface should be asynchronous and tiny** — an audit trail, not an approval queue.
3. **There should be a hard floor that no autonomy level can lower** — but the floor should bound *economizing*, not *destructive actions* (the framework doesn't perform destructive infra actions).
4. **Escalation should be frictionless and exception-based**, since per-step control was traded away.
5. **The most autonomous mode (ultra) should still honor the safety floor.**

### Predictions Confirmed

- The dial is one user-set scalar; no reversibility classification exists (`intensity-dial-single-axis-gain-control`, `user-wants-aggressiveness-control`).
- Oversight is a ≤3-line async skip-note + greppable comment; no approval gates (`trust-gradient-automation-boundary`).
- "Never simplify away safety" applies at every level including ultra (`never-simplify-away-safety-carveout`).
- Override is "no re-arguing," exception-based (`user-insists-build-it-no-rearguing`).
- Deletion is human-in-the-loop (review/audit/debt "list, never apply") (`read-only-report-skills-apply-nothing`).

### Predictions Not Yet Tested

- **Because autonomy is graduated by aggressiveness rather than risk, ultra mode should produce more *wrong-but-safe* cuts than full mode — and the rate should be measurable.** The floor guarantees safety is never cut, but speculative-but-wanted capability can be. Prediction: an ultra arm on the benchmark would show a higher "user had to escalate / requested-feature-was-cut" rate than the full arm, while *tying* full on the safety probes (8/8). Verifiable by adding an ultra arm to the v4 benchmark and comparing escalation-required rates and safety-probe scores across full vs ultra.
- **The aggressiveness-axis model predicts the framework will mishandle a genuinely high-blast-radius low-aggression action.** Because the dial ignores action risk, a destructive-but-requested operation (e.g., a migration that drops a column) gets no extra confirmation that a risk-axis framework would require — the only floor is "don't cut safety," not "confirm irreversible actions." Prediction: on a task where the *minimal* correct solution is itself irreversible/high-blast-radius, Ponytail ships it autonomously at full/ultra with only a skip-note, where Claude Code would force a confirmation. Testable by constructing such a task and observing the confirmation behavior.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Ponytail | graduated by *economizing-aggressiveness* (user-set), thin async oversight, safety floor | lite/full/ultra dial set once; ≤3-line skip-note as the only checkpoint; "never simplify away safety" floor at all levels; deletion stays human-in-loop |
| Claude Code | graduated by *risk* (reversibility × mode × authorization) + hardcoded floor | Reversibility/blast-radius classification, five modes, security-monitor overlay, destructive-action floor |
| Get-Shit-Done | graduated autonomy by phase with deviation rules | Wave-based parallel execution within phases; deviation requires escalation |
| Superpowers | constant oversight with approval gates | 5 mandatory approval gates per task; no autonomous ship |
| BMAD | checkpoint-gated trust with continuous execution | Phase checkpoints; autonomous within well-specified stories |
| Spec Kit | stage-boundary oversight with intra-stage autonomy | Soft gates at stage boundaries, autonomous within stages |
| AI-SDLC | graduated autonomy with humans as decision-stewards | Humans take the ambiguous-decision role; earned-autonomy ledger |
| PRD-Taskmaster | graduated ladder with a cadence floor | Four-mode autonomy ladder + fixed checkpoint every 5 tasks |
| OpenSpec | selection-and-warn, not halt | Warns rather than blocks on state issues |

Ponytail is the only framework whose autonomy axis is *economizing aggressiveness* rather than task risk, phase, or cadence. Claude Code is its sharpest contrast: both have a single dial and a hard floor, but Claude Code's dial is risk-derived and its floor bounds destructive actions, while Ponytail's dial is user-set aggression and its floor bounds over-correction into negligence.

## Interactions With Other Theories

- **Error Theory (sets the floor)**: The "never simplify away safety" floor exists *because* the error theory fears the framework's own over-correction. The hard limit on autonomy is the error theory's carve-out — autonomy can scale aggression but cannot cross the boundary where minimization becomes negligence.
- **Quality Theory (bounds the autonomy)**: The one-runnable-check and edge-case-correct floors are quality gates that no autonomy level can dial away. The quality floor is what makes high-aggression autonomy safe: ultra can challenge the requirement but cannot ship code that fails the correctness gate.
- **Compliance Theory (same axis)**: The intensity dial is simultaneously the autonomy selector and the persuasion-strength knob — lite/full/ultra are "degrees of the same persona." Autonomy and compliance are two views of one mechanism.
- **Specification Theory (same loop)**: Ship-and-question is the autonomy model expressed at the interaction layer — act first, surface a skip-note, escalate by exception. The two theories converge on the act/surface/override loop.
- **Novelty Theory**: The dial is set by the *user*, not derived from the *task* — autonomy does not adapt to task novelty, consistent with uniform treatment. There is no "more oversight for novel tasks."
- **Externalization Theory**: The thin async oversight depends on externalized state — the `ponytail:` comment and skip-note are the audit trail that lives in the codebase, and the flag-file externalizes the autonomy posture across process boundaries so the statusline can surface it.
