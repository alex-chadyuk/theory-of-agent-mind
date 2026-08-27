# Pattern: Deletion-Oriented Tagged Review

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: review (single-axis structured review)
- **Rigidity**: mandatory (within the review/audit skills)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail-review/SKILL.md
- **Lines**: 13-48
- **Quote**:
> Review diffs for unnecessary complexity. One line per finding: location, what
> to cut, what replaces it. The diff's best outcome is getting shorter.
>
> ## Format
>
> `L<line>: <tag> <what>. <replacement>.`...
>
> Tags:
> - `delete:` dead code, unused flexibility, speculative feature. Replacement: nothing.
> - `stdlib:` hand-rolled thing the standard library ships. Name the function.
> - `native:` dependency or code doing what the platform already does. Name the feature.
> - `yagni:` abstraction with one implementation, config nobody sets, layer with one caller.
> - `shrink:` same logic, fewer lines. Show the shorter form.
> ...
> End with the only metric that matters: `net: -<N> lines possible.`

### Additional Occurrences
- **skills/ponytail-audit/SKILL.md:12-35** — the same tag vocabulary and format applied repo-wide, "Rank findings biggest cut first," ending `net: -<N> lines, -<M> deps possible.`
- **skills/ponytail-review/SKILL.md:31-42** — the negative/positive example pair: ❌ verbose hedging vs ✅ `L12-38: stdlib: 27-line validator class. "@" in email, 1 line...`
- **skills/ponytail-review/SKILL.md:48** — "If there is nothing to cut, say `Lean already. Ship.` and stop."

## Pattern Description

The review and audit skills perform a **single-axis, deletion-oriented** review: they hunt *only* for over-engineering, never correctness or security, and they output findings in a rigid one-line tagged format — `L<line>: <tag> <what>. <replacement>.` — terminating in a single negative metric, `net: -<N> lines possible.` Five tags partition the kinds of cut: `delete:` (remove, replace with nothing), `stdlib:` (reinvented standard library), `native:` (dependency doing the platform's job), `yagni:` (single-use abstraction), `shrink:` (same logic, fewer lines).

The behavior is defined as much by what it *refuses* as what it does: it lists findings but never applies them ("Does not apply the fixes, only lists them"), it deliberately excludes correctness/security/performance (those "go to a normal review pass, not this one"), and it forbids the verbose hedging style of conventional review (the ❌ example "have you considered whether all these validation rules are needed at this stage?" is replaced by a terse tagged line). When there is nothing to cut, the entire output collapses to "Lean already. Ship."

## Underlying Theory

The belief is that conventional code review is **diluted and hedge-prone**: it mixes many concerns (correctness, security, style, complexity) and expresses them as soft questions ("have you considered...?") that the author can deflect. By isolating *one* axis (over-engineering) and forcing a *terse, prescriptive* format (tag + exact replacement + line delta), the review becomes actionable and un-hedgeable — each finding names the specific cut and the specific replacement.

This is the output-cap discipline (SKILL.md:53-61) transposed onto review: a hedging review paragraph is "complexity smuggled back in as prose" in the reviewer's voice. The single negative metric (`net: -N`) makes the review's value scalar and comparable — the only success measure is how much can be removed. The deliberate scoping-out of correctness prevents the over-engineering review from becoming a general review that dilutes its focus, and the "lists, never applies" rule keeps it a *recommendation* artifact so the human/agent stays in control of the cut.

## Mechanism

### Structure
```
for each region of diff (review) or tree (audit):
    classify any over-engineering as one of {delete, stdlib, native, yagni, shrink}
    emit: "L<line>: <tag> <what>. <replacement>."
rank (audit only): biggest cut first
terminate: "net: -<N> lines[, -<M> deps] possible."  OR  "Lean already. Ship."
# never: apply fixes, flag correctness/security/perf, flag the minimal check
```

### Enforcement
- Prose-defined in the review/audit SKILL.md files; one-shot report skills (not persistent modes).
- The format is reinforced by a worked ❌/✅ contrast pair that shows the rejected verbose style next to the required terse style.
- Scope guards: explicit boundaries section excludes correctness/security/perf and protects the minimal check from deletion (review:52-54).
- No hook enforcement; relies on the model following the format.

### Variations
- **ponytail-review**: scoped to a *diff*; ends `net: -<N> lines possible.`
- **ponytail-audit**: scoped to the *whole repo*; adds a `Hunt` checklist of structural smells, ranks biggest-cut-first, and ends `net: -<N> lines, -<M> deps possible.`
- Both share the identical tag vocabulary and the "lists, never applies, one-shot" contract.

## Cross-References

### Relies On Assumptions
- Conventional review is diluted by mixing concerns and weakened by hedging language.
- A single negative line-delta metric is a meaningful proxy for review value.
- Separating the over-engineering pass from the correctness pass produces sharper findings.

### Protected By Interceptions
- review:53-54 ("never flag the minimal check as bloat") prevents the deletion-oriented review from undoing the one-runnable-check rule — an interception protecting one pattern from another.
- The boundaries section intercepts scope creep into correctness/security.

### Composes With Patterns
- `ponytail--cognitive--subtractive-negative-space-reasoning` (the review *is* negative-space reasoning applied to existing code; `net: -N` is its metric)
- `ponytail--behavioral--code-first-explanation-capped-output` (the terse one-line format is the output cap for reviews)
- `ponytail--behavioral--debt-harvest-ledger-of-deferred-shortcuts` (audit and debt are sibling one-shot report skills)

### Instances Across Frameworks
- **open-spec** `open-spec--cognitive--three-dimension-audit-reasoning.md` — a structured multi-dimension audit; ponytail's is deliberately *single*-dimension by contrast.
- **open-spec** `open-spec--cognitive--calibrated-severity-selection.md` — severity calibration; ponytail replaces severity with a tag taxonomy and a single line-delta.
- Contrast: SDLC review patterns (ai-sdlc cross-harness review) are *gates that block merges*; ponytail's review is a non-blocking, non-applying advisory report — it never sits in a workflow.

### Theory Linkage
Serves the **economy-of-output theory** applied to existing code (not just newly-written): the success metric is removal. Also serves a **legibility theory** — review findings must be terse and prescriptive (tag + replacement) to be actionable, the same anti-hedging stance as the output cap.

## Economic Attributes
- **Cost Tier**: low — a one-shot report; the tight format caps reviewer token spend.
- **When to Skip**: when nothing is over-engineered ("Lean already. Ship."); for correctness/security concerns (those go to a different pass).
- **Tradeoff**: gains sharp, actionable deletion findings at the cost of single-axis scope (misses anything that isn't over-engineering — by design).
