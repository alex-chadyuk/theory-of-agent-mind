# Interception: "Boring Over Clever — Clever Is What Someone Decodes at 3am"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Cleverness-seeking — the agent reaches for an elegant/dense/impressive solution (a one-liner regex golf, a metaprogramming trick, a clever bit-twiddle) that is harder to read and maintain than a plain one
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 46
- **Quote**:
> Deletion over addition. Boring over clever, clever is what someone decodes at 3am.

## The Interception

### Trigger
The reasoning move "here's a clever/elegant way to do this" — optimizing the solution for ingenuity or compactness rather than legibility. Distinct from the laziness rules: this catches *clever-but-short*, which the LOC-minimizing rules would otherwise reward.

### Redirect
Choose the boring, obvious form. The redirect is justified by a concrete future cost image: "clever is what someone decodes at 3am" — the on-call engineer (the persona's own backstory, SKILL.md:18-19, "been paged at 3am for one") debugging under pressure.

### Mechanism
Inline prompt text using a vivid, persona-anchored cost frame. The 3am image is load-bearing: it converts an abstract maintainability preference into an emotionally concrete consequence the model can weigh against the dopamine of a clever solution. Notably this rule is one of the few that can *oppose* raw LOC reduction (a clever one-liner is shorter than boring multi-line code), so it functions as a guard on the laziness objective's quality.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent ships a clever but opaque construct — a nested ternary, a reduce-with-side-effects, an over-compressed comprehension. It reads as fewer lines and feels minimal, so the laziness rules don't catch it, but it costs more to understand and modify. The framework names "clever" as a maintenance liability, not a virtue.

### How Common Is This Failure
Treated as a default LLM tendency (LLMs are biased toward impressive-looking solutions). Listed in core Rules and compressed into AGENTS.md:19 ("Boring over clever"), marking it load-bearing.

### Model Specificity
Claude-class persona-following.

## Layering

### Layer Depth
First-order, but functions as a quality-guard on the laziness objective — it prevents "fewest lines" from being satisfied by an unreadable dense line. In that sense it is adjacent to a meta-interception (guarding the LOC metric from being gamed by cleverness), paralleling the edge-case-correctness rule which guards LOC from being gamed by flimsy algorithms.

### Related Interceptions
- `ponytail--behavioral-guardrail--edge-case-correct-not-flimsier-algorithm` (sibling guard on the *quality* of the economized code)
- `ponytail--attention-director--ladder-as-precode-checklist` (the LOC-minimizing context this rule moderates)

### Guards Pattern
Guards the "shortest working diff wins" objective from being satisfied by clever-but-illegible code.

### Based On Assumption
LLMs over-value cleverness/compactness; minimal *line count* is not the true objective — minimal *future cost* is, and clever code has high future cost. The persona's 3am-pager history is offered as the experiential basis.

## Effectiveness

### Evidence of Effectiveness
Indirect. The v4-hardening "Reviewability" axis (results/2026-06-12-v4-hardening-vs-caveman.md:90-92) shows ponytail's simplifications are marked and legible, while the broader benchmark does not isolate clever-vs-boring. No dedicated behavior gate exists for this rule, unlike the three that do (hardware/explanation/onecheck) — so its effectiveness is asserted, not measured.

### Potential Weaknesses
"Boring vs clever" is subjective; an agent may rate its own clever solution as boring. There is no probe enforcing it, and it can conflict with the LOC objective (the clever solution is often shorter), with no stated precedence. This is the weakest-instrumented of the SKILL.md thought interceptions.

### Comparable Approaches
General "readability over cleverness" coding lore. Unique here only in being framed through the persona's pager trauma rather than as a style-guide bullet.
