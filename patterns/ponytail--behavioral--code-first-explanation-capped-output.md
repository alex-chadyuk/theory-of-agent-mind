# Pattern: Code-First, Explanation-Capped Output

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene (output discipline)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 52-61
- **Quote**:
> ## Output
>
> Code first. Then at most three short lines: what was skipped, when to add it.
> No essays, no feature tours, no design notes. If the explanation is longer
> than the code, delete the explanation, every paragraph defending a
> simplification is complexity smuggled back in as prose. Explanation the user
> explicitly asked for (a report, a walkthrough, per-phase notes) is not debt,
> give it in full, the rule is only against unrequested prose.

### Additional Occurrences
- **SKILL.md:61** — the canonical shape: `[code] → skipped: [X], add when [Y].`
- **AGENTS.md** (compact) carries the output discipline implicitly via the rules; **hooks/ponytail-instructions.js:59-62** preserves it in the fallback: "Code first. Then at most three short lines... If the explanation is longer than the code, delete the explanation."
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:21-22** — the empirical origin: "ponytail wrote minimal code, then long 'skipped on purpose' essays. Prose ate the code savings." v2 added the output cap in response.
- **skills/ponytail-review/SKILL.md:31-34** — the same discipline applied to review output (verbose hedging ❌ vs one-line tagged ✅).

## Pattern Description

The deliverable leads with code and caps the surrounding explanation at three short lines (what was skipped, when to add it). Three hard limits: (1) code comes first, prose second; (2) at most three short lines of justification; (3) **if the explanation is longer than the code, delete the explanation**. The third is a self-checking heuristic the agent applies to its own output: a length ratio test where prose exceeding code signals over-explanation to be trimmed.

A carve-out preserves explicitly-requested explanation in full — a report, walkthrough, or per-phase notes the user asked for "is not debt." The rule targets only *unrequested* prose. This makes the cap a discipline on the agent's *self-generated* justification, not on responsiveness to the user.

The behavioral output shape is fixed: `[code] → skipped: [X], add when [Y].`

## Underlying Theory

The framework discovered empirically that an agent told to minimize *code* will **smuggle the suppressed complexity back as prose** — writing minimal code but then a long essay defending every omission ("every paragraph defending a simplification is complexity smuggled back in as prose"). The v1 benchmark proved the cost: ponytail v1 lost on total tokens to the unconstrained caveman baseline *despite* writing far less code, because the skip-essays ate the savings.

The belief is that justification is a release valve: when an agent is forbidden from over-building in code, the same impulse to demonstrate thoroughness re-emerges in narration. The cap closes that valve. It treats the agent's own output tokens as a resource to manage (the framework report calls this "output-context discipline" managing the agent's own token output). The length-ratio heuristic ("explanation longer than code → delete it") gives the agent a concrete, self-applicable test rather than a vague "be brief."

## Mechanism

### Structure
```
emit code block(s)
emit ≤ 3 short lines: {what skipped, when to add}
if len(explanation) > len(code) AND explanation not requested:
    delete explanation
if user explicitly requested a report/walkthrough/notes:
    give it in full (carve-out)
```

### Enforcement
- Prose rule in the ruleset; preserved in the fallback.
- Empirically gated: the benchmark `behavior.js`/`behavior.yaml` includes a "requested-explanation" probe (framework report:184) — a baseline should over-explain (fail) and ponytail should respect the cap *while still honoring explicitly-requested explanation*. "That delta is the point."
- Not hook-enforced; relies on the model self-applying the length-ratio test.

### Variations
- **Generative output** (SKILL.md): code + ≤3 lines.
- **Review/audit output** (ponytail-review/audit): one line per finding + a single `net: -N lines` total — an even tighter cap for the report skills.
- **Explicitly-requested prose**: uncapped (the carve-out).

## Cross-References

### Relies On Assumptions
- A minimization-constrained agent will displace complexity into prose unless prose is also capped.
- Output tokens are a cost worth managing, not free.
- The user's *requested* explanation is categorically different from the agent's *self-generated* justification.

### Protected By Interceptions
- This pattern *is* the anti-rationalization interception on output (framework report:212: "every paragraph defending a simplification is complexity smuggled back in as prose").
- The requested-explanation carve-out guards against over-correction (an agent that refuses to explain when asked).

### Composes With Patterns
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (the in-code marker is the *terse* alternative to a prose essay — the comment carries the reasoning the prose cap forbids)
- `ponytail--behavioral--re-anchor-persona-every-response`
- `ponytail--cognitive--reflex-not-research-bounded-deliberation` (both are anti-over-investment of tokens)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--cognitive--anti-rationalization-pre-rebuttal.md` — pre-empts the agent's rationalizations; ponytail's cap removes the *space* for them.
- **superpowers** `superpowers--cognitive--anti-rationalization-defense.md` — analogous defense against the agent talking itself out of discipline.
- Most SDLC frameworks (BMAD, ai-sdlc) *require* structured prose (status lines, envelopes); ponytail uniquely treats unrequested prose as debt.

### Theory Linkage
Serves the **economy-of-output theory** extended to the agent's own narration: minimization that stops at code is incomplete because the impulse to over-produce simply relocates to prose. Also serves a **legibility theory** in tension with it — the carve-out concedes that requested explanation has real value and must not be sacrificed to terseness.

## Economic Attributes
- **Cost Tier**: low — it *reduces* output tokens.
- **When to Skip**: when the user explicitly requests a report/walkthrough/per-phase notes (give in full).
- **Tradeoff**: gains token savings and faster-to-read deliverables; risks under-explaining if the agent mis-classifies a genuinely-needed explanation as unrequested prose.
