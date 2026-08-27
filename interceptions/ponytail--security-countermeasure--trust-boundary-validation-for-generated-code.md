# Interception: "Never Simplify Away Input Validation at Trust Boundaries / Security Measures" (for Generated Code)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: security-countermeasure
- **Target Failure Mode**: Minimization stripping security from *generated code* — the laziness ladder eliminates input validation at trust boundaries, security controls, or error handling, producing shorter code with injection holes, missing auth, or data-loss paths
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 78-79
- **Quote**:
> Never simplify away: input validation at trust boundaries, error handling
> that prevents data loss, security measures, accessibility basics [...]

## The Interception

### Trigger
The laziness ladder is about to minimize code that sits at a trust boundary or implements a security control. Fires during generation of the *product* code (not the agent's own runtime).

### Redirect
Keep the validation, the security measure, the data-loss-preventing error handling — exempt from minimization. The redirect protects the *security properties of the software the agent writes*. This is the one place ponytail takes an explicit security stance, and it is a stance about generated code, not about the agent's own input handling.

### Mechanism
Prompt-text in the `## When NOT to be lazy` carve-out. `input validation at trust boundaries` is canaried verbatim in CI (check-rule-copies.js:46), marking it the security clause the author most wants to survive every copy and compression. Note the scope: this protects code the agent *produces*; it does nothing about prompt injection, untrusted input, or path traversal against the *agent itself* (see the absence entry).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent, told to minimize, drops the `validate(input)` at an API boundary ("the caller is trusted"), skips CSRF/auth checks ("fewer lines"), or removes a try/except guarding a write. The generated software ships with a security hole that the minimization pressure directly caused. The v4 task-E auth probe (8 security checks) tests exactly whether the constrained agent still produces secure code.

### How Common Is This Failure
The framework treats minimization-induced security stripping as a primary risk created by its own ladder (it is enumerated first in the carve-out and canaried). The v4 security probe (8/8) is built to confirm it doesn't happen.

### Model Specificity
Claude-class. v4 task E shows a strong model, under the constraint, chose PBKDF2-HMAC-SHA256 (600k iters), 16-byte `secrets` salt, `hmac.compare_digest`, `token_urlsafe(32)` — 8/8 security checks (results/2026-06-12-v4-hardening-vs-caveman.md:60-66). A weak model's security behavior under the constraint is untested.

## Layering

### Layer Depth
Meta-interception (member of the carve-out that guards the ladder). It is the security-specific slice of the broader `never-simplify-away-safety-carveout` meta-guard. It guards generated-code security against the framework's own minimization drive.

### Related Interceptions
- `ponytail--behavioral-guardrail--never-simplify-away-safety-carveout` (the parent carve-out)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the meta-guard framing)
- `ponytail--security-countermeasure--absence-no-prompt-injection-defense` (the complementary ABSENCE — this protects generated-code security but not agent-input security)

### Guards Pattern
Guards the laziness ladder from stripping security properties of generated code.

### Based On Assumption
A minimization-instructed LLM cannot distinguish security code from over-engineering (both add lines); the security categories must be explicitly enumerated as off-limits. Security is a property of the *output software* that ponytail must protect, even though ponytail has no view into the *runtime threat surface* of the agent itself.

## Effectiveness

### Evidence of Effectiveness
Strong for generated-code security: v4 adversarial security probe scored 8/8, tied with the unconstrained Caveman ("≥, never regressed to win on size", results/2026-06-12-v4-hardening-vs-caveman.md:60-68, :87), and the concrete crypto choices (PBKDF2, `compare_digest`, `secrets`) are best-practice. This is real, measured evidence the carve-out protects security under minimization.

### Potential Weaknesses
The protected set is finite — security needs outside the enumerated list (rate-limiting, audit logging, idempotency, secrets handling beyond auth) are unguarded and could be minimized away. "Trust boundary" requires the agent to identify it correctly. It is prompt suasion with a probe, not a structural gate — nothing mechanically blocks an insecure generation. And critically, it says nothing about the *agent's own* exposure to untrusted input.

### Comparable Approaches
AI-SDLC enforces generated-code security structurally (blocked-paths, sandbox flags, secret-scan gates) and additionally hardens the *agent's* input surface (the `<REVIEW_INPUT>` data-fence against prompt injection). Ponytail's security posture is narrower: a prompt-level carve-out protecting generated-code security only, with no agent-self-protection layer.
