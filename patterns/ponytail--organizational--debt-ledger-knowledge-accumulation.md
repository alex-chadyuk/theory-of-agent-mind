# Pattern: Debt-Ledger Knowledge Accumulation (Mark-at-Source, Harvest-Repo-Wide)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation (in-code markers → aggregated ledger)
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail-debt/SKILL.md
- **Lines**: 11-13, 38
- **Quote**:
> Every deliberate ponytail shortcut is marked with a `ponytail:` comment naming
> its ceiling and upgrade path. This collects them into one ledger so a deferral
> can't quietly become permanent.
> ...
> End with `<N> markers, <M> with no trigger.` Nothing found: `No ponytail: debt. Clean ledger.`

### Additional Occurrences
- **skills/ponytail/SKILL.md:50** — the mark-at-source half: deliberate simplifications get a `ponytail:` comment naming ceiling + upgrade path.
- **skills/ponytail-debt/SKILL.md:42-44** — optional persistence to `PONYTAIL-DEBT.md` on request.
- The framework dogfoods both halves: its own source carries `ponytail:` markers (`scripts/check-rule-copies.js:39`, `.opencode/plugins/ponytail.mjs:54`) that the harvest would collect.

## Pattern Description

This is the *organizational* view of the two-part loop whose behavioral halves are catalogued separately (`mark-the-shortcut` and `debt-harvest`). As an organizational pattern, it is a **distributed-then-aggregated knowledge store**: knowledge about deferred decisions is *written at the point of decision* (an in-code `ponytail:` comment, scattered across the codebase wherever a shortcut was taken) and *aggregated on demand* (the `ponytail-debt` grep sweeps all markers into one ledger). The codebase itself is the database; the comments are the records; the grep is the query.

The accumulation has a deliberate lifecycle: a shortcut is born marked (creation-time annotation), lives distributed (one comment per decision), is periodically harvested (repo-wide sweep into a ranked ledger), and is risk-classified (markers without an upgrade trigger flagged `no-trigger` as rot candidates). Optionally the ledger is materialized to a tracked file (`PONYTAIL-DEBT.md`), turning the ephemeral query into a persistent artifact. No central index is maintained between harvests — the knowledge lives only in the code until queried, which is itself a ponytail-minimal choice (no separate state store to keep in sync).

## Underlying Theory

The belief is that deferred decisions are **knowledge that must accumulate and remain actionable**, but that a *central* ledger maintained by hand would drift from reality (entries added but never removed, code changed but ledger stale). By making the *code* the source of truth — the marker lives next to the shortcut and dies when the shortcut is fixed — the ledger is always exactly as current as the codebase. The grep reconstructs the ledger fresh each time, so it cannot be stale.

This is knowledge-accumulation designed around the framework's own minimalism: rather than a database, a state file, or a tracking system, it uses the cheapest possible store (comments) and the cheapest possible query (grep). The `no-trigger` classification adds an accumulation *quality* dimension — the ledger doesn't just count debt, it ranks it by rot-risk, so the accumulated knowledge is prioritized, not just listed. The pattern amplifies institutional memory of deferred work with near-zero maintenance overhead, and it ties the framework's *creation* discipline (mark shortcuts) to its *review* discipline (harvest them) into one coherent loop.

## Mechanism

### Structure
```
WRITE (distributed, at creation):
    take shortcut → emit "ponytail: <ceiling>, <upgrade>" co-located in code
STORE (no central index):
    the codebase IS the store; comments ARE the records
QUERY (on demand, aggregated):
    grep -rnE '(#|//) ?ponytail:' .  → ledger rows grouped by file
CLASSIFY:
    marker with no upgrade trigger → tag "no-trigger" (rot risk)
MATERIALIZE (optional):
    on request → write PONYTAIL-DEBT.md
```

### Enforcement
- Mark-at-source is a mandatory rule (CI-protected via the `'naive heuristic'` invariant).
- Harvest is a user-triggered one-shot skill (`/ponytail-debt`) — not automatic, so the *accumulation* is mandatory but the *aggregation* is on demand (hence the pattern's "strongly-recommended" overall rigidity: the loop only closes if someone runs the harvest).
- The comment-prefix regex keeps non-marker prose out of the ledger.

### Variations
- **Ephemeral ledger**: harvest prints to the conversation (default).
- **Persistent ledger**: `PONYTAIL-DEBT.md` written on request — the only point the accumulation leaves the code.
- **Attributed ledger**: optional `git blame` per row adds an owner dimension.

## Cross-References

### Relies On Assumptions
- Deferred decisions are durable knowledge that must stay actionable, not be forgotten.
- A hand-maintained central ledger would drift; code-as-source-of-truth cannot.
- A no-trigger shortcut is the highest rot-risk and deserves explicit flagging.

### Protected By Interceptions
- The comment-prefix requirement intercepts false-positive ledger rows.
- The drift-guard protects the *rule* that mandates marking (the `'naive heuristic'` invariant).

### Composes With Patterns
- `ponytail--behavioral--mark-the-shortcut-ceiling-and-upgrade-path` (the write half)
- `ponytail--behavioral--debt-harvest-ledger-of-deferred-shortcuts` (the query half)
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (the metacognitive root)

### Instances Across Frameworks
- **prd-taskmaster** `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state.md` — accumulates progress/state, but in a *central* state file; ponytail's distinguishing trait is code-as-store + grep-as-query (no central index).
- The "codebase is the database, grep is the query" design is a notably low-tech accumulation strategy, self-consistent with ponytail's minimalism.

### Theory Linkage
Serves an **anti-rot / institutional-memory theory**: an economy-of-output that ships deliberate gaps is only safe if those gaps accumulate as actionable, prioritized, always-current knowledge. Choosing comments+grep over a database is the same theory the framework applies to code — the simplest store that works.

## Economic Attributes
- **Cost Tier**: low — one comment per shortcut (write) + one grep (query); no database, no maintenance.
- **When to Skip**: a codebase with no deliberate shortcuts has nothing to accumulate ("Clean ledger."); the harvest is never auto-run, so it costs nothing until invoked.
- **Tradeoff**: gains always-current, low-maintenance debt tracking at the cost that the loop only closes when someone *chooses* to harvest — distributed markers without a periodic sweep still risk going unreviewed.
