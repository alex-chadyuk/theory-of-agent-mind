# Interception: Drift Guard — Single-Source-of-Truth Integrity for the Ruleset

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Silent ruleset divergence — the framework maintains one canonical ruleset copied into 13 host adapters and a hardcoded fallback; an edit to one copy that isn't propagated lets the hosts silently enforce *different* rules, and a reworded load-bearing rule could vanish from a copy unnoticed
- **Delivery Mechanism**: structural-constraint (CI byte-compare + invariant assertion)

## Source Evidence

- **File**: scripts/check-rule-copies.js
- **Lines**: 29-59
- **Quote**:
> for (const [relPath, normalize] of copies) {
>   const actual = normalize(read(relPath));
>   if (actual !== canonical) { console.error(`${relPath} drifted from AGENTS.md`); failed = true; }
> }
> [...]
> const INVARIANTS = ['naive heuristic', 'ONE runnable check', 'flimsier algorithm',
>   'input validation at trust boundaries', 'Lazy code without its check is unfinished'];

## The Interception

### Trigger
CI run (.github/workflows/test.yml:25) and `npm test`. Fires on every push/PR that touches the rule files.

### Redirect
Two checks: (1) byte-compare the 5 thin copies against AGENTS.md's canonical body (frontmatter stripped) — any divergence fails the build with `<file> drifted from AGENTS.md`; (2) assert 5 load-bearing rule phrases survive verbatim in *both* SKILL.md and AGENTS.md. The redirect forces the maintainer back to re-sync before the change can land. ("Changing a rule's wording trips this, which is the reminder to propagate it everywhere", check-rule-copies.js:40.)

### Mechanism
Structural CI gate. The byte-compare enforces exact copy equality; the invariant-canary uses substring presence (not full equality) for the longer SKILL.md/AGENTS.md, asserting that the *load-bearing* phrases specifically are present. The canary list is itself a declaration of what the author considers the framework's irreducible core: the safety carve-out (`input validation at trust boundaries`), the test reflex (`ONE runnable check`, `Lazy code without its check is unfinished`), the robust-variant rule (`flimsier algorithm`), the ceiling-comment rule (`naive heuristic`).

## Failure Mode Analysis

### What Goes Wrong Without This
A maintainer edits SKILL.md to soften the safety carve-out but forgets the Cursor/Windsurf/Cline/Copilot/Kiro copies — now half the hosts enforce the old rule, half the new. Or a refactor accidentally drops "Lazy code without its check is unfinished" from a copy, silently disabling the test reflex on that host. The 13-adapter fan-out makes silent divergence highly likely without enforcement; the framework's behavioral consistency across hosts would erode invisibly.

### How Common Is This Failure
Inherent to any single-source-many-copies architecture (and ponytail has 13 host adapters from one source). The framework treats it as certain enough to gate CI on it.

### Model Specificity
Model-independent — it protects the *artifacts*, not model behavior.

## Layering

### Layer Depth
Meta-interception (integrity layer). It does not catch an LLM failure; it protects the *integrity of the interception artifacts themselves* — ensuring every prompt-level interception is delivered identically across hosts and that the load-bearing ones never silently disappear. It is also the cost-control for the fallback-ruleset countermeasure (which introduces a duplicate that could drift). This is the closest thing ponytail has to a security/integrity control.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--fallback-ruleset-degraded-mode` (introduces a duplicate; though notably the JS fallback is *not* in the drift-guard's copy list — a gap)
- `ponytail--attention-director--sessionstart-ruleset-injection` (delivers the canonical body this protects)
- `ponytail--security-countermeasure--absence-no-prompt-injection-defense` (the contrast: ponytail protects ruleset *integrity* but not *input* integrity)

### Guards Pattern
Guards the single-source-of-truth + invariant-canary organizational pattern; protects the integrity of the rule corpus across the 13-adapter fan-out.

### Based On Assumption
A behavioral framework distributed as many copies will silently diverge without mechanical enforcement; the load-bearing rules in particular must be canaried because their absence is a silent, dangerous failure (the framework appears intact but a key guard is gone). Exact copy equality is enforceable for the compact body; only invariant presence is checkable for the longer files.

## Effectiveness

### Evidence of Effectiveness
Runs in CI (test.yml:25) and is part of `npm test`, so it gates every change. The framework report confirms the 5 thin copies are byte-identical (ponytail.md:165). The invariant list maps exactly to the rules added in v4 hardening — evidence the canary was tightened in lockstep with the rules it protects.

### Potential Weaknesses
The byte-compare covers the 5 Tier-D thin copies and asserts invariants in SKILL.md + AGENTS.md, but does **not** byte-compare the hardcoded JS fallback (ponytail-instructions.js:39-69) — so the fallback can silently drift from SKILL.md, a real gap given the fallback is the degraded-mode ruleset. Substring canary can pass while surrounding context changes meaning. It protects integrity, not correctness of the rules themselves.

### Comparable Approaches
This is a lint/consistency gate, structurally similar to AI-SDLC's `cross-harness-independence-enforcement` and `consistency-checker`-style controls. Ponytail's invariant-canary (assert load-bearing *phrases* survive, rather than full equality) is a lightweight, targeted variant well-suited to files too long to byte-compare.
