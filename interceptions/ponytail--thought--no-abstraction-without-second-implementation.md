# Interception: No Interface/Factory/Abstraction Until a Second Implementation Exists

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Speculative abstraction — the agent reasons "this needs an interface / factory / strategy / config layer" and builds extensibility scaffolding for a single, present use case that has no second consumer
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 44
- **Quote**:
> - No unrequested abstractions: no interface with one implementation, no factory for one product, no config for a value that never changes.

## The Interception

### Trigger
The reasoning trajectory "I should make this extensible / pluggable / configurable" when there is exactly one implementation, one product, or one fixed value. Also fires inside `ponytail-review`/`ponytail-audit` as the `yagni:` tag ("abstraction with one implementation, config nobody sets, layer with one caller", review SKILL.md:27).

### Redirect
Build the concrete single thing. Inline the would-be abstraction until a *second* implementation actually exists. The abstraction is deferred to the moment it is justified by real plurality, not anticipated plurality.

### Mechanism
Inline prompt text in the always-on ruleset, injected via SessionStart hook (Tier A) or per-turn (Tier B). It is a named, enumerated prohibition with three concrete instantiations (interface/factory/config) so the agent can pattern-match its own in-flight design thought against the list.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent writes `interface PaymentProvider` with one `StripeProvider`, an `AbstractRepository` with one concrete repo, a `FormatterFactory` returning one formatter. Each adds a file, an indirection, and a reading cost, while delivering zero present flexibility. The v4-hardening benchmark's `repo.py:L88: yagni: AbstractRepository with one implementation` example (review SKILL.md:38) is the canonical instance.

### How Common Is This Failure
The framework treats it as a default LLM tendency, not an edge case — abstraction-by-default is listed first in the Rules section, signaling it is the most-expected over-build. The audit "Hunt" list (audit SKILL.md:27-29) enumerates single-implementation interfaces, factories with one product, and wrappers that only delegate as the primary repo-wide bloat targets.

### Model Specificity
Calibrated for strong instruction-followers (Claude-class). The llama3.2 result (results/2026-06-15-llama3.2-local.md:34-46) shows a 3.2B model partially absorbs this rule but cannot reliably apply it, so the interception is Claude-tuned.

## Layering

### Layer Depth
First-order. Catches the abstraction-design thought directly before it becomes code.

### Related Interceptions
- `ponytail--thought--scaffolding-for-later-can-scaffold-itself` (same Rules cluster, the "for later" sibling)
- `ponytail--attention-director--ladder-as-precode-checklist` (the ladder's rung 1 YAGNI gate that this rule operationalizes for the abstraction case)
- `ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing` (the exemption: "unrequested" is the key qualifier)

### Guards Pattern
Guards the decomposition/elimination-ladder pattern (rung 1, YAGNI) at the specific failure point of premature generalization.

### Based On Assumption
The agent over-builds by anticipating future variability that usually never arrives; "later can scaffold for itself" — the cost of inlining-now-then-extracting-later is lower than the cost of carrying speculative abstractions.

## Effectiveness

### Evidence of Effectiveness
The v4-hardening benchmark shows ponytail arms shipping 73 LOC (task C dispatcher) vs Caveman's 396 / 10 files (results/2026-06-12-v4-hardening-vs-caveman.md:33) — the dispatcher being precisely the kind of task that invites factory/registry over-build. The extension phase (C, D) shows ponytail honored "requested seams" (duck-typed registry) only when the surprise request justified them (:54), i.e. the abstraction appeared exactly when the second use case did.

### Potential Weaknesses
"Unrequested" is judgment-laden: an agent can rationalize that an abstraction *was* implicitly requested. The rule offers no test for "one implementation" beyond present count, so an agent confident a second implementation is "obviously coming" can defeat it. No structural gate enforces it — it is prompt suasion only.

### Comparable Approaches
This is YAGNI / "rule of three" folklore encoded as an always-on agent constraint. Workflow frameworks in the KB instead expand structure; ponytail is near-polar-opposite, suppressing the abstraction reflex rather than channeling it through a design phase.
