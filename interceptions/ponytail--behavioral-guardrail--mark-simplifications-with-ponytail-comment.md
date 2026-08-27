# Interception: "Mark Deliberate Simplifications With a `ponytail:` Comment"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Silent shortcut misread as ignorance — a deliberate simplification looks, to a later reader or agent, like the author didn't know better, so it gets "fixed" (re-bloated) or left to rot with no record that it was a conscious choice with a known ceiling
- **Delivery Mechanism**: prompt-text (intent-tagging convention)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> - Mark deliberate simplifications with a `ponytail:` comment (`// ponytail: this exists`), simple reads as intent, not ignorance. Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

## The Interception

### Trigger
The agent has just made a deliberate simplification — especially one with a known ceiling (a global lock, an O(n²) scan, a naive heuristic). Fires at the moment the shortcut is committed to code.

### Redirect
Annotate the shortcut in-code with a `ponytail:` comment that (a) marks it as intent not ignorance, and (b) for ceilinged shortcuts, names the ceiling *and* the upgrade trigger (`# ponytail: global lock, per-account locks if throughput matters`). The redirect turns an invisible decision into a self-documenting, machine-harvestable record.

### Mechanism
Prompt text establishing a tagging convention with a strict comment grammar (`ponytail: <ceiling>, <upgrade path>`). The convention is the substrate for two downstream tools: the `ponytail-debt` skill greps `ponytail:` markers into a ledger (debt SKILL.md:14-21), and `ponytail-debt` flags markers with `no-trigger` as silent-rot risks (debt SKILL.md:36-37). The invariant `naive heuristic` is canaried in CI (check-rule-copies.js:43).

## Failure Mode Analysis

### What Goes Wrong Without This
A later reader (human or agent) sees the O(n²) scan and either (a) "fixes" it back into a premature optimization the author deliberately deferred, or (b) never notices it as a deferred decision, so the shortcut silently becomes permanent ("later means never", debt SKILL.md:5). Both defeat the framework's intent: the shortcut was a *choice*, and the choice needs to survive in the code, not just in the chat that produced it.

### How Common Is This Failure
The framework treats lost-intent as inevitable for unmarked shortcuts — the entire `ponytail-debt` skill exists to harvest these markers, and the v4 "Reviewability" axis (results/2026-06-12-v4-hardening-vs-caveman.md:90-92) contrasts ponytail's marked simplifications against Caveman, whose "design trade-offs live in the chat report, invisible to a later reviewer." That contrast is the explicit statement of the failure mode.

### Model Specificity
Claude-class. The grammar is simple enough to generalize, but reliably emitting well-formed ceiling+upgrade comments is an instruction-following task.

## Layering

### Layer Depth
Meta-interception (cross-reader/cross-time). It guards the *output of the laziness ladder* from being misread by a *future* agent or reviewer. Unlike most interceptions which act within one turn, this one defends the simplification against a different reader at a later time — interception-as-provenance. Layer chain: ladder produces a shortcut → comment marks it as intent → ponytail-debt harvests it → no-trigger flag catches rotting ones.

### Related Interceptions
- `ponytail--attention-director--ponytail-debt-grep-forces-consultation` (the harvesting tool that consumes these markers)
- `ponytail--behavioral-guardrail--review-never-flag-minimal-check-as-bloat` (sibling: protects intentional minimalism from being flagged for deletion)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the marker preserves the ceiling the carve-out cares about)

### Guards Pattern
Guards the debt-ledger knowledge-accumulation pattern (markers are its raw input) and protects the laziness ladder's output from cross-time misinterpretation.

### Based On Assumption
A simplification without a record is indistinguishable from a mistake; a later agent/reader cannot recover the author's intent from code alone, so intent must be written into the code itself. Deferred decisions silently rot into permanent ones unless tracked. The comment is cheaper than the lost context.

## Effectiveness

### Evidence of Effectiveness
v4-hardening verified per-arm that every ceiling-bearing shortcut named its upgrade path (results/2026-06-12-v4-hardening-vs-caveman.md:82-85: "global lock→per-account locks (F), no token TTL→add TTL (E)…"), and acceptance criterion 4 ("Ceiling-bearing `ponytail:` comments name upgrade paths") passed. The "Reviewability" head-to-head win against Caveman (:90-92) is direct evidence the convention produces auditable code where the competitor produces invisible trade-offs.

### Potential Weaknesses
A shortcut with no named upgrade trigger gets only a `no-trigger` flag — the convention permits rotting markers, it just labels them. An agent can mark a shortcut with a vague or wrong ceiling. The grep-based harvest only finds the comment prefixes the stack uses (debt SKILL.md:21). Purely conventional — nothing enforces that every simplification is actually marked.

### Comparable Approaches
This is `TODO`/`FIXME`/`XXX` comment culture, formalized with a grammar (ceiling + trigger) and a dedicated harvesting skill. The structured grammar and the `no-trigger` rot-detection are ponytail's contribution over generic comment tags. No KB workflow framework has an in-code intent-provenance convention of this kind.
