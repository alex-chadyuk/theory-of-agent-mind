# Interception: Hardcoded Fallback Ruleset — Anti-Context-Loss / Degraded-Mode Countermeasure

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Injection-source unreadable — if SKILL.md can't be read (missing, moved, permission error), the injection mechanism would emit nothing and the agent would silently run unconstrained, with no signal that the framework failed to activate
- **Delivery Mechanism**: hook (hardcoded fallback string)

## Source Evidence

- **File**: hooks/ponytail-instructions.js
- **Lines**: 39-69, 80-85
- **Quote**:
> try {
>   return 'PONYTAIL MODE ACTIVE — level: ' + effectiveMode + '\n\n' +
>     filterSkillBodyForMode(fs.readFileSync(SKILL_PATH, 'utf8'), effectiveMode);
> } catch (e) {
>   return getFallbackInstructions(effectiveMode);
> }

## The Interception

### Trigger
`getPonytailInstructions` fails to read SKILL.md (the runtime source of truth). The catch block fires.

### Redirect
Return a hardcoded, self-contained ruleset (`getFallbackInstructions`, lines 39-69) instead of nothing. The fallback carries the persona, the full six-rung ladder, the rules, the output cap, the "When NOT to be lazy" carve-out, and the boundaries — a degraded-but-present constraint. The agent stays constrained even when the source file is gone.

### Mechanism
Structural — a try/catch around the file read, with the fallback as a string constant embedded in the hook JS. What the fallback *includes* reveals the author's view of the minimum viable ruleset: notably it keeps the entire carve-out (validation, data-loss, security, accessibility, hardware, one-runnable-check) and the ladder verbatim, but drops the intensity table and worked examples — i.e. the safety guards are deemed non-negotiable even in degraded mode, the mode-specific tuning is not.

## Failure Mode Analysis

### What Goes Wrong Without This
SKILL.md is missing (bad install, moved file, packaging error), the read throws, and the injection emits empty — the agent runs at full default over-building behavior with no constraint and no error surfaced to the user. The framework would fail silently and invisibly, the worst failure mode for a behavioral framework (it appears installed but does nothing).

### How Common Is This Failure
Rare per-session but catastrophic when it happens (total framework inactivity). The framework treats it as worth maintaining a hand-written duplicate of the entire ruleset — accepting a single-source-of-truth violation (two copies of the rules) in exchange for degraded-mode resilience.

### Model Specificity
Model-independent for the fallback delivery; honoring it is Claude-class.

## Layering

### Layer Depth
Meta-interception. It guards the *injection mechanism* (the attention-director that delivers all the prompt interceptions) against its own failure. If injection is the substrate for every prompt-level interception, the fallback is the guard that keeps that substrate functioning when the source is unreadable. Layer chain: SKILL.md → injection → (on failure) fallback ruleset.

### Related Interceptions
- `ponytail--attention-director--sessionstart-ruleset-injection` (the mechanism this guards)
- `ponytail--attention-director--per-turn-system-prompt-injection` (also guarded by the same fallback)
- `ponytail--failure-mode-countermeasure--drift-guard-invariant-canary` (the inverse: that guard ensures the *two copies* of the rules don't diverge — the cost of having a fallback)

### Guards Pattern
Guards the context-injection organizational pattern against source-file unavailability.

### Based On Assumption
The runtime source file may be unreadable in some deployments; a behavioral framework that silently emits nothing on read-failure is worse than one that emits a degraded ruleset, because silent inactivity is undetectable. Resilience is worth the maintenance cost of a duplicated ruleset.

## Effectiveness

### Evidence of Effectiveness
The fallback is exported and unit-testable (`getFallbackInstructions` is a named export, ponytail-instructions.js:88-92), and the drift guard's invariant-canary (check-rule-copies.js:42-59) exists partly to keep the fallback and SKILL.md in sync. The fallback's content fidelity (it preserves the entire carve-out) shows the author treats the safety guards as the non-negotiable core to retain under degradation.

### Potential Weaknesses
The fallback is a *manual* copy of SKILL.md — it can drift out of sync (the drift guard checks AGENTS.md and the 5 thin copies, but does **not** byte-compare the JS fallback string, so the fallback could silently lag a SKILL.md change). A user gets no explicit "running in fallback mode" warning — the degradation is invisible. It is shorter than SKILL.md, so degraded mode is genuinely weaker.

### Comparable Approaches
AI-SDLC's hooks fail *safe-open* (silent exit, never block the session) — ponytail fails *safe-constrained* (emit a degraded ruleset). The contrast is instructive: AI-SDLC's hook failure removes a gate (permissive), ponytail's hook failure preserves the constraint (still restrictive), matching each framework's intent.
