# Theory: Specification by Shipping a Default and Questioning the Request — Adversarial Collaborative Discovery

## Metadata
- **Framework**: Ponytail
- **Theory Type**: specification-theory
- **Spectrum Position**: a minimalist, *adversarial* collaborative-discovery — the spec is discovered by shipping a lazy default and letting the user react, while the request itself is questioned rather than faithfully translated; it actively resists formal translation
- **Date Extracted**: 2026-06-15

## The Theory

Ponytail treats specification as something *discovered by shipping*, not gathered up-front and not faithfully translated into a formal artifact. When a request is complex or ambiguous, the agent does not pause to elicit requirements, build a PRD, or run a spec pipeline. It ships the minimal version that probably covers the need *and questions the request in the same response* — "Did X; Y covers it. Need full X? Say so." The specification is recovered from the user's reaction: silence ratifies the lazy default; an explicit escalation ("yes, full X") refines it. Crucially, the discovery is *adversarial*: the agent does not assume the request is correct as stated. It interrogates it — "Do you actually need X, or does Y cover it?" — on the theory (inherited from the error theory) that requests, like code, are inflated by an over-building bias and should be challenged before being built. The framework actively *resists* formal translation: there is no PRD, no spec-to-task pipeline, no elicitation phase, no git/SDLC conventions. Specification is a one-turn act of shipping-plus-interrogation, with the user holding final authority via frictionless override ("User insists → build it, no re-arguing"). It is collaborative-discovery stripped to its leanest form and given an adversarial edge.

## Spectrum Positioning

### The Spectrum
- `collaborative-discovery` (intent extraction, Socratic dialogue, dream-to-spec) ←——————→ `formal-translation` (requirements gathering, structured specs, PRD pipelines)

### This Framework's Position

Far on the collaborative-discovery side, but a *minimalist and adversarial* variant unlike any other on that end. Most collaborative-discovery frameworks (Get-Shit-Done's dream extraction, BMAD's expert-facilitated elicitation) discover the spec *before* building, through dialogue. Ponytail discovers it *by* building — ship first, question second, refine on the user's reaction — and it treats the request as something to be contested, not faithfully captured.

Evidence:

1. **Ship-and-question is the specification mechanism.** `ship-and-question-in-one-response` documents the act/ask collapse: "act on the lazy default now, and make the question non-blocking by attaching it to the delivered work." The spec is not elicited; it is *proposed by a shipped artifact* and revised by reaction. This is the sharpest divergence from frameworks that resolve ambiguity by halting/escalating (ai-sdlc, superpowers).

2. **The request is questioned, not translated.** `ship-lazy-surface-override` and the AGENTS.md compact form ("Question complex requests: 'Do you actually need X, or does Y cover it?'") establish that the agent's stance toward the request is *interrogative*. A formal-translation framework treats the request as ground truth to be decomposed faithfully; Ponytail treats it as an over-built hypothesis to be challenged.

3. **It actively resists formal translation.** `no-git-or-sdlc-conventions` (informative absence) and `absence-of-orchestration-and-pipeline` document that there is *no* PRD, no spec pipeline, no stage gates. "It governs the shape of the code produced, and is silent on how that code is versioned." Building a spec pipeline would itself be over-building — the specification theory is policed by the framework's own ladder.

4. **The user holds final authority via frictionless override.** `user-wants-less-code` + the "no re-arguing" clause: the agent ships unilaterally but yields instantly. The trust model is *act → surface → (optional) override*, not *ask → wait → act*. Discovery is collaborative because the user's reaction is the deciding input — but the agent leads.

5. **The intensity dial scales the adversarial edge.** At lite the agent merely *names* the lazier alternative and the user picks (discovery led by the user); at full it ships-and-questions; at ultra it *challenges the requirement* outright. The same discovery act, dialed from deferential to adversarial.

### What the Opposite Would Look Like

A formal-translation framework (Spec Kit, AI-SDLC) would treat the request as authoritative input to be faithfully captured and decomposed: specify → plan → tasks → implement, with a Definition-of-Ready gate that refuses dispatch until ambiguity is resolved. It would *never* ship before the spec was settled, and it would not question whether the user "actually needs X" — its job is to translate X correctly, not to contest it. BMAD would convene named expert personas (Mary the Analyst, John the PM) to facilitate a 12-step PRD with 13-step validation before a line of code. Ponytail builds none of this: there is no artifact between request and code, and the request itself is fair game for challenge.

## Evidence

### Assumptions Explained

- **[ponytail--user-interaction--ship-lazy-surface-override](../assumptions/ponytail--user-interaction--ship-lazy-surface-override.md)** — The trust model: agent ships unilaterally, surfaces what it skipped, user overrides. Specification is recovered from the override loop, not an elicitation phase.
- **[ponytail--user-interaction--user-wants-less-code](../assumptions/ponytail--user-interaction--user-wants-less-code.md)** — The presumption that licenses adversarial questioning: the user's request is assumed to be reducible, so "do you actually need X?" is a service, not insubordination.
- **[ponytail--development-workflow--no-git-or-sdlc-conventions](../assumptions/ponytail--development-workflow--no-git-or-sdlc-conventions.md)** — The informative absence: no spec/PR/SDLC machinery; the framework has "no theory of delivery stages, only a theory of per-unit code output."
- **[ponytail--user-interaction--user-is-technical-reads-code](../assumptions/ponytail--user-interaction--user-is-technical-reads-code.md)** — Discovery-by-shipping only works if the user can read the shipped artifact and its skip-note to judge the default.

### Patterns Explained

- **[ponytail--behavioral--ship-and-question-in-one-response](../patterns/ponytail--behavioral--ship-and-question-in-one-response.md)** — The core specification act: build the lazy version *and* surface the question in one turn; never block on a clarification.
- **[ponytail--organizational--absence-of-orchestration-and-pipeline](../patterns/ponytail--organizational--absence-of-orchestration-and-pipeline.md)** — The structural refusal of a spec pipeline; "the YAGNI rung applied to the framework's own architecture."
- **[ponytail--cognitive--intensity-dial-single-axis-gain-control](../patterns/ponytail--cognitive--intensity-dial-single-axis-gain-control.md)** — Scales the adversarial edge of discovery from lite (user picks) to ultra (challenge the requirement).

### Interceptions Explained

- **[ponytail--behavioral-guardrail--ship-and-question-never-stall](../interceptions/ponytail--behavioral-guardrail--ship-and-question-never-stall.md)** — Intercepts the blocking-clarification reflex; forbids stalling on an answer the agent can default.
- **[ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing](../interceptions/ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing.md)** — Caps the adversarial edge: once the user overrides, the interrogation stops. Prevents discovery-by-challenge from turning into stubbornness.
- **[ponytail--priority-override--explicitly-requested-exempt-from-simplification](../interceptions/ponytail--priority-override--explicitly-requested-exempt-from-simplification.md)** — The explicit request is ground truth and exempt from the ladder; the adversarial stance applies only to the *unstated* surplus.

## Explanatory Power

### What This Theory Predicts

1. **No PRD, no spec artifact, no elicitation phase.** Specification should be a one-turn act, not a pipeline.
2. **Ambiguity should resolve by acting, not halting.** The framework should ship a default rather than block on a clarifying question.
3. **The request should be treated as contestable**, not authoritative — the agent should question scope, not just translate it.
4. **The user's reaction (especially silence) should be the deciding input**, with frictionless override.
5. **The adversarial edge should be user-tunable**, since some users want the agent to challenge and others want it deferential.

### Predictions Confirmed

- No PRD/spec/SDLC machinery (`no-git-or-sdlc-conventions`, `absence-of-orchestration-and-pipeline`).
- Ship-and-question resolves ambiguity by acting; "never stall on an answer you can default" (`ship-and-question-in-one-response`).
- The request is questioned ("Do you actually need X?") (`ship-lazy-surface-override`).
- Override is frictionless ("no re-arguing") and the explicit request is exempt (`user-insists-build-it-no-rearguing`, `explicitly-requested-exempt-from-simplification`).
- The dial scales lite→ultra from "user picks" to "challenge the requirement" (`intensity-dial-single-axis-gain-control`).

### Predictions Not Yet Tested

- **Ship-and-question should trade lower latency for a measurable wrong-scope rate.** The pattern bets the cost of being wrong (user says "actually, full version") is lower than the cost of always asking. Prediction: on a benchmark task with a genuinely under-determined spec, ship-and-question will produce a measurable rate of "default was wrong, user escalated" turns that a clarify-first framework (Spec Kit's bounded questioning) would avoid — quantifiable by an A/B with a clarify-first arm, measuring total turns-to-correct-scope.
- **The review-mode dual ontology predicts a *hidden* specification surface for diff-review that the user-facing model never exposes.** (Reviewer seed §5.) `review` is simultaneously a config-valid mode (`ponytail-config.js:17`), an `INDEPENDENT_MODES` member that short-circuits the instruction builder to a one-line pointer (`ponytail-instructions.js:8,74-76`), *and* deliberately excluded from the user-facing intensity dial (lite/full/ultra). The framework models a skill-invocation (review a diff) as a pseudo-mode in its state machine but hides it from the intensity UX. Prediction: this dual ontology will leak — a user who sets `PONYTAIL_DEFAULT_MODE=review` will get the one-line-pointer degenerate behavior rather than a coherent persona, because `review` was never meant to be a *standing* spec for how to build, only an on-demand spec for how to critique. Verifiable by setting the default mode to `review` and observing the empty/degenerate instruction injection.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Ponytail | minimalist *adversarial* collaborative-discovery | Ship-and-question in one turn; question the request ("do you actually need X?"); no PRD/pipeline; user reaction is the spec; dial scales the adversarial edge |
| Get-Shit-Done | strongly collaborative-discovery | Dream extraction, Socratic questioning, user vision as start, minimal formal structure |
| BMAD | center-left, expert-facilitated hybrid | Named-persona elicitation + 12-step PRD + 13-step validation + artifact cascade |
| Spec Kit | structured translation with recommendation | specify→plan→tasks pipeline, bounded clarifying questions, recommendation-first |
| AI-SDLC | collaborative-discovery then formal-translation across a DoR seam | DoR gate refuses dispatch until ambiguity resolved |
| Superpowers | strongly formal-translation | Structured decomposition gates, formal specs, no brainstorming |
| OpenSpec | delta-formalism with an explore buffer | Delta specs, exploration buffer before formalization |
| PRD-Taskmaster | bucketed discovery then rubric translation | Discovery buckets → rubric-scored PRD |
| Claude Code | front-loaded discovery then formal translation | Plan mode (read-only discovery) then formal build |

Ponytail is the only framework that recovers the spec *from a shipped artifact's reception* rather than from pre-build dialogue or a formal document — and the only one whose stance toward the request is *adversarial* (question it) rather than *faithful* (translate it) or *facilitative* (elicit it). Get-Shit-Done shares the discovery end but discovers before building; Ponytail discovers by building.

## Interactions With Other Theories

- **Error Theory (predicts this theory)**: The over-building default applies to *requests*, not just code. If the agent's gravity is toward over-building, the user's request is presumed inflated too — so the agent questions it rather than translating it faithfully. The adversarial edge of the specification theory is the error theory pointed at the request.
- **Quality Theory (underwrites this theory)**: Ship-and-question is only safe because "less code ≠ broken code" is *proven* by the correctness gate. The agent can ship a minimal default *because* the quality theory guarantees the minimal version still executes; without the correctness proof, shipping-before-asking would be reckless.
- **Autonomy Theory**: Ship-and-question *is* the autonomy model at the interaction level — act first, surface a skip-note, escalate by exception. The specification theory and autonomy theory converge on the same act/surface/override loop, dialed by intensity.
- **Compliance Theory**: The persona's value ("question complex requests") is what *persuades* the agent to interrogate the spec; the adversarial stance is a learned character trait, not a structural gate.
- **Novelty Theory**: One discovery procedure (ship-and-question) for every task, regardless of novelty — the framework does not switch to formal elicitation for "novel" specs, consistent with uniform treatment.
- **Externalization Theory**: The skip-note (`[code] → skipped: X, add when Y`) externalizes the *unbuilt* portion of the spec into the codebase — the discovery record persists as an in-code comment, harvestable by `ponytail-debt`. The specification's negative space becomes durable externalized state.
