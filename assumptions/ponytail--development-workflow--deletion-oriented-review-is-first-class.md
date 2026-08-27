# Assumption: Deletion-Oriented Review/Audit Is a First-Class Development Activity

## Metadata
- **Framework**: Ponytail
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail-review/SKILL.md
- **Lines**: 13-15, 44-48
- **Quote**:
> Review diffs for unnecessary complexity. One line per finding: location, what to cut, what replaces it. The diff's best outcome is getting shorter.
> [...] End with the only metric that matters: `net: -<N> lines possible.`

### Supporting Evidence
- **File**: skills/ponytail-audit/SKILL.md, Lines 12-14 — whole-repo audit, "Rank findings biggest cut first," ending `net: -<N> lines, -<M> deps possible.`
- **File**: skills/ponytail-review/SKILL.md, Lines 23-28 — the five finding tags are all subtractive: `delete:`, `stdlib:`, `native:`, `yagni:`, `shrink:`.
- **File**: README.md, Lines 159-161 — `/ponytail-review` "hands back a delete-list"; `/ponytail-audit` audits "the whole repo for over-engineering."
- **File**: skills/ponytail-review/SKILL.md, Lines 51-52 — "Complexity only, correctness bugs, security holes, and performance go to a normal review pass, not this one."

## The Assumption

The framework assumes that *reviewing code specifically to delete it* is a distinct, valuable, first-class activity — separate from correctness review — worth dedicated tooling (review, audit, debt skills). It assumes "the diff's best outcome is getting shorter" and that the single metric worth reporting is net lines removable. Code-reduction is elevated to its own review discipline, with its own format, scope, and success metric.

## Why This Is an Assumption

Conventional review fuses correctness, security, performance, and style into one pass. Ponytail assumes complexity-reduction deserves its *own* pass, explicitly excluding correctness/security/performance ("go to a normal review pass, not this one"). This bets that over-engineering is a sufficiently distinct and prevalent problem that hunting it deserves dedicated, single-purpose review — and that mixing it with correctness review would dilute it. A framework not making this assumption would have no deletion-focused review at all, or would fold "is this too complex?" into general review as a minor concern. Ponytail makes it the *whole point* of three of its five skills.

## Implications

- Three of five skills (review, audit, debt) are deletion-oriented one-shot reports; only the core skill is generative.
- Review is scoped to *complexity only* and deliberately blind to correctness/security/performance — a narrow, opinionated tool.
- The success metric is reductive (`net: -N lines`), reinforcing that *less* is the goal of review itself.
- Review *lists* but never *applies* ("Does not apply the fixes, only lists them") — deletion decisions are surfaced for the human, not executed unilaterally (unlike code-writing, which is unilateral).

## Dependencies and Conflicts

### Depends On
- The user-wants-less-code assumption (deletion is valuable to the user)
- The agent can recognize over-engineering (single-impl interfaces, hand-rolled stdlib)

### Conflicts With
- Unified-review frameworks that treat complexity as one concern among many
- The unilateral-action trust model — here review lists rather than applies, a more cautious stance for *deletion* than for *creation*

### Related Patterns
- Tagged-finding (delete/stdlib/native/yagni/shrink) review pattern
- Biggest-cut-first ranking (audit)

### Related Interceptions
- "never flag the minimal check as bloat" intercepts over-deletion in review
- The terse-format examples intercept verbose hedging review style

### Theory Linkage
- Extends the over-building theory into a *retrospective* mode: not only avoid over-building, but actively hunt and remove existing over-engineering as a standing activity.
