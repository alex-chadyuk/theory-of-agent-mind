# Interception: "User Insists → Build It, No Re-Arguing"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: The constrained agent re-litigating the user — having internalized "be lazy," the agent keeps pushing back on a user who has already chosen the full version, re-arguing for the minimal one and refusing or stalling on the explicit request
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 79-81
- **Quote**:
> [...] anything explicitly requested. User insists on the full version →
> build it, no re-arguing.

## The Interception

### Trigger
The user has explicitly requested the full / non-lazy version, or insisted after the agent offered a lazy alternative. The agent's now-ingrained minimization persona is about to argue again for the smaller solution instead of complying.

### Redirect
Build the full version. Stop arguing. "Anything explicitly requested" is exempt from the laziness ladder, and an insisting user terminates the negotiation immediately ("no re-arguing"). Authority over the build decision is returned to the user.

### Mechanism
Prompt text that establishes user-deferential precedence: the explicit request *overrides* the entire laziness apparatus. It is a one-shot conflict-resolution rule — the moment the user insists, the constraint yields. Pairs with the lite-level "User picks" (SKILL.md:67) and the ship-and-question pattern (which offers the lazy version *once*, then defers).

## Failure Mode Analysis

### What Goes Wrong Without This
A persona told "ACTIVE EVERY RESPONSE, no drift back to over-building" can become *over-constrained*: it treats the user's request for the full version as itself the over-build to resist, and keeps proposing the minimal version, hedging, or asking "are you sure you need X?" on every turn. The user, who has decided, is now fighting their own tool. This is the persistence clause's failure mode (the constraint becoming adversarial to the user).

### How Common Is This Failure
The framework anticipates it as a direct consequence of the strong persistence clause ("Still active if unsure", SKILL.md:24-25) — a persona biased toward staying on can over-apply against explicit instructions. It is enumerated as a guardrail precisely because the persistence clause makes it likely.

### Model Specificity
Claude-class. Strong instruction-followers can over-honor a persona; the rule tells them when to drop it.

## Layering

### Layer Depth
Meta-interception. It guards the *persistence clause* (`ponytail--behavioral-guardrail--active-every-response-no-drift`) from over-firing against the user. The persistence clause keeps the constraint on; this clause carves out the one case where the constraint must yield — explicit user override. Layer chain: laziness ladder → persistence (keep it on) → "user insists" (but yield to explicit override).

### Related Interceptions
- `ponytail--behavioral-guardrail--active-every-response-no-drift` (the persistence clause this guards against)
- `ponytail--behavioral-guardrail--ship-and-question-never-stall` (the one-time question this caps — question once, don't re-argue)
- `ponytail--priority-override--explicitly-requested-exempt-from-simplification` (the precedence rule this is the conflict-resolution face of)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (parent carve-out)

### Guards Pattern
Guards the persona-persistence pattern and the ship-and-question pattern from degrading into nagging / refusal against an explicit user decision.

### Based On Assumption
A strongly persistent constraint risks turning the agent into an adversary of the user's stated wishes; user authority must explicitly trump the constraint, and the negotiation must be bounded (one offer, then comply). The user is trusted to know when they genuinely need the full version.

## Effectiveness

### Evidence of Effectiveness
Indirect. The lite-mode design ("User picks", SKILL.md:67) and the ship-and-question pattern (one offer, then default) operationalize the bounded-negotiation principle. No behavior gate measures re-arguing specifically. The v4 extension phase shows ponytail "honored the requested seams" (results/2026-06-12-v4-hardening-vs-caveman.md:54) — evidence it builds what is asked rather than re-arguing.

### Potential Weaknesses
Relies on the agent recognizing "insistence" vs a first offer — an agent could under-recognize insistence and keep arguing, or over-recognize it and abandon a genuinely useful push-back too early. No structural enforcement. The boundary between "question once" and "re-arguing" is fuzzy.

### Comparable Approaches
This is a deference/authority-precedence rule. AI-SDLC's hooks instead *deny* certain actions regardless of user instruction (hook-deny-overrides-prompt) — the opposite stance: AI-SDLC overrides the user for safety, ponytail yields to the user on build scope. The contrast reflects ponytail's advisory-at-the-boundary design.
