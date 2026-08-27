# Pattern: Debt-Harvest — Ledger of Deferred Shortcuts

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: recovery / commit-discipline (deferred-work tracking)
- **Rigidity**: mandatory (within the ponytail-debt skill)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail-debt/SKILL.md
- **Lines**: 11-38
- **Quote**:
> Every deliberate ponytail shortcut is marked with a `ponytail:` comment naming
> its ceiling and upgrade path. This collects them into one ledger so a deferral
> can't quietly become permanent.
>
> ## Scan
>
> `grep -rnE '(#|//) ?ponytail:' .`  (add other comment prefixes if your stack uses them)
> ...
> `<file>:<line> — <what was simplified>. ceiling: <the limit named>. upgrade: <the trigger to revisit>.`
> ...
> Flag the rot risk: any `ponytail:` comment that names no upgrade path or
> trigger gets a `no-trigger` tag, those are the ones that silently rot.
> End with `<N> markers, <M> with no trigger.`

### Additional Occurrences
- **skills/ponytail-debt/SKILL.md:42-44** — "Reads and reports only, changes nothing. To persist it, ask and it writes the ledger to a file (e.g. `PONYTAIL-DEBT.md`)."
- The harvest depends entirely on the upstream `ponytail--behavioral--mark-the-shortcut-ceiling-and-upgrade-path` behavior having populated the codebase with markers.

## Pattern Description

A one-shot behavioral routine that **harvests** all `ponytail:` markers across the repo into a structured debt ledger. The mechanism is a single grep (`grep -rnE '(#|//) ?ponytail:' .`) skipping `node_modules`/`.git`/build output; each hit becomes one ledger row of the form `<file>:<line> — <what was simplified>. ceiling: <limit>. upgrade: <trigger>.`, grouped by file. The routine ends with a count and — critically — flags every marker that names *no upgrade path* with a `no-trigger` tag, because those are "the ones that silently rot." Output: `<N> markers, <M> with no trigger.`

The behavior is deliberately read-only by default ("changes nothing") and only persists to a file (`PONYTAIL-DEBT.md`) on explicit request. It closes the loop opened by the mark-the-shortcut behavior: shortcuts are tagged at creation time, then periodically swept up into a single visible, actionable list. The `no-trigger` flag is the rot detector — a shortcut without a revisit trigger is the one most likely to become permanent.

## Underlying Theory

The belief, stated outright, is that **"later means never"** (debt:6) — a deferred decision, left scattered across the codebase as individual comments, quietly becomes permanent because no one assembles the picture. Marking a shortcut at creation (the mark-the-shortcut behavior) is necessary but insufficient: the markers must be *collected* to be acted on, or they remain invisible at the repo scale.

The harvest amplifies the value of the marker convention by making the deferred work *legible in aggregate*. The `no-trigger` detection encodes a sharper belief: a shortcut without a stated revisit-trigger is strictly more dangerous than one with, because it has no condition that would ever prompt re-evaluation. By surfacing those specifically, the routine converts an unbounded "we'll get to it" into a bounded, prioritizable list. The grep-based mechanism is itself a ponytail-style minimal solution: no database, no tooling, just a regex over comment prefixes (the comment-prefix requirement "keeps prose that merely mentions the convention out of the ledger," debt:24).

## Mechanism

### Structure
```
grep -rnE '(#|//) ?ponytail:' .   (skip node_modules/.git/build)
for each hit:
    row = "<file>:<line> — <simplified>. ceiling: <limit>. upgrade: <trigger>."
    if no upgrade/trigger named: tag row "no-trigger"
group rows by file
terminate: "<N> markers, <M> with no trigger."  OR  "No ponytail: debt. Clean ledger."
optionally (on request): write ledger to PONYTAIL-DEBT.md
```

### Enforcement
- Prose-defined one-shot skill; the grep is the deterministic core.
- Read-only by default (a safety/minimality discipline — does not mutate the repo unbidden).
- No automatic scheduling — it runs when invoked (`/ponytail-debt`); the framework does not auto-harvest, keeping it a user-triggered sweep.

### Variations
- **Ephemeral report** (default): prints the ledger to the conversation.
- **Persisted ledger** (on request): writes `PONYTAIL-DEBT.md`.
- **Owner annotation** (optional): "add `git blame -L<line>,<line>`" to attribute each row.

## Cross-References

### Relies On Assumptions
- Deferred decisions become permanent unless aggregated into a visible list ("later means never").
- A shortcut with no revisit-trigger is the highest rot risk.
- A grep over comment prefixes is sufficient tooling (no ledger database needed).

### Protected By Interceptions
- The comment-prefix requirement (`(#|//) ?ponytail:`) intercepts false positives from prose that merely mentions the convention.

### Composes With Patterns
- `ponytail--behavioral--mark-the-shortcut-ceiling-and-upgrade-path` (produces the markers this harvests — strict upstream dependency)
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (the metacognitive root)
- `ponytail--organizational--debt-ledger-knowledge-accumulation` (the organizational view of the same loop)
- `ponytail--behavioral--deletion-oriented-tagged-review` (sibling one-shot report skill)

### Instances Across Frameworks
- **prd-taskmaster** `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state.md` — accumulating deferred/progress state; ponytail's is harvested from in-code markers rather than a central state file.
- The grep-the-codebase-for-markers mechanism is unusually low-tech compared to other frameworks' structured-state stores — a self-consistent application of ponytail's own minimalism.

### Theory Linkage
Serves an **anti-rot error-theory**: the economy-of-output deliberately leaves gaps (shortcuts), and those gaps are only safe if there is a mechanism that prevents them from silently becoming permanent. The harvest is that mechanism, and `no-trigger` detection is its risk prioritizer.

## Economic Attributes
- **Cost Tier**: low — one grep plus formatting; read-only.
- **When to Skip**: when there are no markers ("Clean ledger."); not run automatically, so it costs nothing until invoked.
- **Tradeoff**: gains aggregate visibility of deferred work at near-zero cost; depends entirely on the upstream mark-the-shortcut behavior being followed, so its coverage is only as good as the markers in the code.
