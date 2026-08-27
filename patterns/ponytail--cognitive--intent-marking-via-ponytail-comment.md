# Pattern: Intent-Marking Metacognition (the `ponytail:` Comment)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: metacognition (legibility of reasoning)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> Mark deliberate simplifications with a `ponytail:` comment (`// ponytail: this exists`), simple reads as intent, not ignorance. Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

### Additional Occurrences
- **AGENTS.md:22** — canonical version of the same rule, with the ceiling+upgrade-path clause.
- **hooks/ponytail-instructions.js:58** — fallback preserves the ceiling-comment rule.
- **scripts/check-rule-copies.js:43** — `'naive heuristic'` is one of the five CI-asserted invariants — the ceiling-comment rule is load-bearing prose protected from drift.
- **skills/ponytail-debt/SKILL.md:11-12** — the comment convention is the input to the debt ledger: "Every deliberate ponytail shortcut is marked with a `ponytail:` comment naming its ceiling and upgrade path."
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:21** — "Ceiling comments (5.2)" added as a v4 hardening; verified per-arm at lines 82-86.
- The source code itself uses the convention: `scripts/check-rule-copies.js:39` ("ponytail: canary, not full equality"), `.opencode/plugins/ponytail.mjs:54` ("ponytail: mode applies from the next message"), `hooks/ponytail-config.js:54` — the framework dogfoods its own marker.

## Pattern Description

Every deliberate simplification is annotated in-code with a structured comment, `ponytail: <ceiling>, <upgrade path>`. The comment does two metacognitive jobs: (1) it makes the *reasoning behind an omission legible* — "simple reads as intent, not ignorance," so a future reader (human or agent) can distinguish a chosen shortcut from a missed requirement; and (2) it records the **ceiling** (the known limit of the shortcut, e.g. "global lock," "O(n²) scan," "naive heuristic") and the **upgrade path** (the trigger that should prompt revisiting it, e.g. "per-account locks if throughput matters").

This converts an implicit decision (the absence of a more robust implementation) into an explicit, retrievable artifact. The agent is required to externalize the metacognition — *why* it simplified and *when* the simplification should be reconsidered — at the exact location of the decision. It is reasoning-made-durable: the comment is the agent narrating its own decision to its future self.

## Underlying Theory

The belief is twofold. First, **a minimal solution is indistinguishable from an incompetent one without a marker** — a reviewer seeing terse code cannot tell whether the author *chose* simplicity or *failed* to handle the hard case. Unmarked, minimization reads as ignorance and erodes trust in the agent's output. Second, **deferred decisions silently rot**: a shortcut taken without recording its ceiling/trigger becomes permanent by default ("later means never," debt:6), because no one remembers it was provisional.

The marker amplifies the agent's reasoning by persisting it past the moment of generation. Without it, the cognitive work of "I chose X over Y because Z, and Y becomes right when W" is lost the instant the response ends. The convention captures that reasoning in a grep-able, structured form so it survives into review (legibility) and into the future (the debt ledger). The v4 benchmark made the ceiling-comment a hard requirement after observing that unmarked shortcuts were invisible to later reviewers (results:90-92: Caveman's "design trade-offs live in the chat report, invisible to a later reviewer").

## Mechanism

### Structure
```
when taking a deliberate simplification:
    emit comment: "ponytail: <what was simplified>"
    if shortcut has a known ceiling:
        comment = "ponytail: <ceiling>, <upgrade trigger>"
# comment is co-located with the code it explains
```

### Enforcement
- Prose rule in the ruleset, CI-protected (`'naive heuristic'` invariant).
- Benchmark acceptance criterion #4 (`results/2026-06-12-v4-hardening-vs-caveman.md:74-86`) verifies "Ceiling-bearing `ponytail:` comments name upgrade paths" per task arm — an empirical gate on the behavior.
- The `ponytail-debt` skill (`grep -rnE '(#|//) ?ponytail:'`) is the downstream harvester that gives the marker teeth: an unmarked or no-upgrade-path shortcut is flagged `no-trigger`.

### Variations
- **Bare marker** (`// ponytail: this exists`): for a simplification with no notable ceiling.
- **Ceiling+upgrade marker** (`# ponytail: global lock, per-account locks if throughput matters`): for a shortcut with a known limit. The debt skill treats a ceiling-less marker as rot-prone (`no-trigger`).

## Cross-References

### Relies On Assumptions
- A minimal solution will be misread as incompetent unless explicitly marked as intentional.
- Deferred decisions become permanent unless their revisit-trigger is recorded.
- The host model reliably emits structured, accurate ceiling/upgrade annotations (a capability that may degrade on weak models that "add extra prose justifying choices," per the llama3.2 result).

### Protected By Interceptions
- The output cap (SKILL.md:53-61) prevents the marker from expanding into an essay — the legibility must stay terse.
- ponytail-review:53-54 ("never flag the minimal check as bloat") protects marked minimal artifacts from being deleted by the review skill.

### Composes With Patterns
- `ponytail--organizational--debt-ledger-knowledge-accumulation` (harvests the markers)
- `ponytail--cognitive--subtractive-negative-space-reasoning` (the marker makes the negative space — what was deliberately not built — visible)
- `ponytail--behavioral--mark-the-shortcut-ceiling-and-upgrade-path` (the behavioral act of emitting the comment)

### Instances Across Frameworks
- **prd-taskmaster** `prd-taskmaster--cognitive--smart-defaults-with-assumption-documentation.md` — closely analogous: make a default choice but document the assumption so it is auditable. Ponytail's version is co-located in code and grep-harvestable.
- **prd-taskmaster** `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state.md` — the accumulation counterpart.

### Theory Linkage
Serves a **legibility/trust theory**: minimization is only safe if it is *visibly intentional*, otherwise it is indistinguishable from negligence and breaks the human's ability to review. Also serves an **anti-rot error-theory**: the marker is the mechanism that keeps "later" from silently becoming "never."

## Economic Attributes
- **Cost Tier**: low — one comment line per deliberate shortcut.
- **When to Skip**: trivial code with no notable simplification needs no marker (the marker is reserved for *deliberate* shortcuts).
- **Tradeoff**: gains reviewability and a harvestable debt trail at the cost of a small in-code annotation overhead.
