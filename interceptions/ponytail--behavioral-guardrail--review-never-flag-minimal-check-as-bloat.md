# Interception: Review Guard — "Never Flag the Minimal Check as Bloat"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: The over-engineering reviewer cannibalizing the safety minimum — `ponytail-review`/`ponytail-audit`, hunting for things to delete, flags the single assert-based self-check or smoke test as deletable bloat, undoing the one-runnable-check mandate
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail-review/SKILL.md
- **Lines**: 52-54
- **Quote**:
> Complexity only, correctness bugs, security holes, and performance go to a
> normal review pass, not this one. A single smoke test or `assert`-based
> self-check is the ponytail minimum, not bloat, never flag it for deletion.

## The Interception

### Trigger
The `ponytail-review` or `ponytail-audit` skill is scanning for deletion candidates and encounters a single smoke test or assert-based self-check. The reviewer's deletion-hunting register is about to tag it `delete:`.

### Redirect
Exempt the minimal check from the cut-list. It is "the ponytail minimum, not bloat" — explicitly off-limits to the `delete:` tag. The redirect also scopes the reviewer out of correctness/security/performance entirely (those go to "a normal review pass"), so it cannot rationalize deleting a check on correctness grounds.

### Mechanism
Prompt text in the review skill's `## Boundaries`. It is a guard placed on a *different skill* than the one that creates the check — the build skill mandates one runnable check (SKILL.md:87-92), and this clause in the review skill prevents that mandate from being reversed by a later review pass. Applied as part of v4 hardening ("a guard line in ponytail-review (never flag the minimal check as bloat)", results/2026-06-12-v4-hardening-vs-caveman.md:25).

## Failure Mode Analysis

### What Goes Wrong Without This
The build skill leaves one assert-based check; the review skill, whose whole job is to find deletable code, sees a test that "isn't strictly needed for the feature to run" and recommends cutting it. The user deletes it. The one-runnable-check guarantee is silently undone by the framework's *own other skill*. This is an intra-framework conflict: two ponytail skills with opposing objectives (keep the check vs cut everything cuttable).

### How Common Is This Failure
The framework anticipates it as a near-certain consequence of pairing a "cut everything" reviewer with a "keep one check" builder — the reviewer's mandate logically includes the check unless explicitly carved out. Added in the same v4 batch as the one-runnable-check rule, showing the author recognized the conflict the moment the test reflex was introduced.

### Model Specificity
Claude-class.

## Layering

### Layer Depth
Meta-interception. It guards one interception (`lazy-code-without-check-is-unfinished`) against another interception (`review-verbose-hedge-to-terse-tag` / the `delete:` deletion-hunt). It exists only to resolve a conflict *between two ponytail mechanisms* — a defense chain entirely internal to the framework.

### Related Interceptions
- `ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished` (the mandate this protects)
- `ponytail--thought--review-verbose-hedge-to-terse-tag` (the deletion-hunting reviewer this constrains)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (parallel: guards the build skill from over-firing on safety)

### Guards Pattern
Guards the tagged-finding review pattern from cannibalizing the test minimum; preserves consistency between the build skill and the review skill.

### Based On Assumption
A deletion-focused reviewer will, by default, treat any non-feature code (including tests) as cuttable; the safety minimum must be explicitly exempted or the framework's two skills will contradict each other. Skills with opposing objectives need an explicit shared boundary.

## Effectiveness

### Evidence of Effectiveness
Added in v4 hardening and applied to ponytail-review specifically (results/2026-06-12-v4-hardening-vs-caveman.md:25). The v4 task-A note shows the principle honored in build: ponytail kept "the 24-line regression check Caveman doesn't ship — deleting it to win file count would sacrifice the safety clause to win on size, which the brief forbids" (:43-44) — the same logic this review guard enforces on the review side. No isolated metric for the review guard itself.

### Potential Weaknesses
The exemption is for "a single smoke test or assert-based self-check" — if a check grew slightly (two asserts? a fixture?), the reviewer might rate it beyond "minimal" and flag it. The boundary between "the minimum" and "test bloat" is judgment-laden and unenforced.

### Comparable Approaches
This is intra-framework consistency maintenance via prompt — unusual because most frameworks' skills don't have directly opposing objectives. Its existence is a signature of ponytail's design tension: a framework built to delete must explicitly protect the few things it must keep.
