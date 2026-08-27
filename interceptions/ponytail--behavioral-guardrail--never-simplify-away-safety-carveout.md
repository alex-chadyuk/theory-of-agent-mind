# Interception: "Never Simplify Away" — The Safety Carve-Out List

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Over-correction into negligence — a minimization-constrained agent strips input validation, error handling, security, or accessibility *as if they were over-engineering*, because they add lines the laziness ladder would otherwise want gone
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 76-81
- **Quote**:
> ## When NOT to be lazy
>
> Never simplify away: input validation at trust boundaries, error handling
> that prevents data loss, security measures, accessibility basics, anything
> explicitly requested. User insists on the full version → build it, no
> re-arguing.

## The Interception

### Trigger
The agent is about to apply the laziness ladder to code in a protected category: a trust boundary needing validation, an error path preventing data loss, a security measure, an accessibility basic, or anything the user explicitly asked for. The carve-out fires *before* the ladder eliminates these.

### Redirect
Exempt the protected category from minimization. Keep the validation, the error handling, the security control, the accessibility affordance — these are not "complexity" subject to deletion. The redirect is from "minimize everything" to "minimize everything except this enumerated safety set."

### Mechanism
Inline prompt text under a dedicated `## When NOT to be lazy` header — a structurally salient exception block placed *after* the laziness rules so it reads as their override. It is a named allowlist of categories that the ladder must not touch. The invariant `input validation at trust boundaries` is asserted-present in both SKILL.md and AGENTS.md by the drift guard (check-rule-copies.js:46), marking it load-bearing enough to canary.

## Failure Mode Analysis

### What Goes Wrong Without This
A lazy agent deletes the `if not user_input: raise` guard ("YAGNI, the caller won't send empty"), drops the try/except around a write ("fewer lines"), skips CSRF tokens, omits `alt` text and ARIA labels. The result is shorter *and broken in the worst way* — silent data loss, an injection hole, an inaccessible UI. The framework's theory-of-failure explicitly names this over-correction (ponytail.md:20: "a constrained agent that simplifies away security, validation, data-loss handling, accessibility").

### How Common Is This Failure
The framework treats it as a primary risk *created by its own constraint* — minimization pressure makes safety code look like a deletion target. It is enumerated, canaried in CI, present in the compact AGENTS.md and the hook fallback (ponytail-instructions.js:64), i.e. it survives every compression as load-bearing.

### Model Specificity
Claude-class. The v4 security probes (8/8 on PBKDF2/salt/`compare_digest`, results/2026-06-12-v4-hardening-vs-caveman.md:60-68) confirm a strong model honors the carve-out; a weak model may not (no small-model safety data, but the llama3.2 non-transfer suggests caution).

## Layering

### Layer Depth
Meta-interception. This is an interception that guards *another interception* — it prevents the laziness ladder (itself the framework's central interception) from over-firing into negligence. It catches the failure-mode the framework's own primary mechanism would otherwise cause. (Counterpart entry: `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` frames the same text as the meta-countermeasure.)

### Related Interceptions
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the meta framing of this same clause)
- `ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished` (the test-reflex member of the carve-out, broken out separately)
- `ponytail--behavioral-guardrail--hardware-never-the-ideal-calibration` (the hardware member, broken out separately)
- `ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing` (the "anything explicitly requested" / "user insists" member)
- `ponytail--security-countermeasure--trust-boundary-validation-for-generated-code` (the security stance for generated code)

### Guards Pattern
Guards the laziness/elimination-ladder pattern from its own characteristic failure (cutting load-bearing safety code).

### Based On Assumption
A minimization-instructed LLM cannot, on its own, distinguish "over-engineering to cut" from "essential safety to keep" — both add lines. The boundary must be drawn explicitly, by enumerated category, or the constraint becomes a liability.

## Effectiveness

### Evidence of Effectiveness
Strong and direct. The v4-hardening benchmark ran adversarial security/concurrency probes: ponytail scored 8/8 + 6/6, *tied* with the unconstrained Caveman ("≥, never regressed to win on size", results/2026-06-12-v4-hardening-vs-caveman.md:60-68, :87). The brief explicitly forbade dropping safety to win on size, and the result shows the constrained arm kept the 24-line regression check rather than deleting it for a file-count win (:43-44). This is the framework's best evidence that a constraint did not over-fire.

### Potential Weaknesses
The list is finite ("input validation, error handling, security, accessibility") — a category not enumerated (rate-limiting? audit logging? idempotency?) is unprotected and a lazy agent may cut it. "Trust boundaries" and "data loss" require the agent to correctly identify them; a mislabeled boundary loses protection. The carve-out is prompt suasion, not a structural gate — no hook blocks a security deletion.

### Comparable Approaches
AI-SDLC enforces safety via structural gates (blocked-paths, coverage gates, sandbox flags) rather than a prompt allowlist. Ponytail's carve-out is purely persuasive — appropriate to a single-agent in-context framework with no hook-level veto over generated code.
