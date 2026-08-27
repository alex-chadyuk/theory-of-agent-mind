# Assumption: The Agent Can Externalize Shortcut State into the Codebase and Harvest It Later

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> Mark deliberate simplifications with a `ponytail:` comment (`// ponytail: this exists`), simple reads as intent, not ignorance. Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

### Supporting Evidence
- **File**: skills/ponytail-debt/SKILL.md, Lines 11-29 — the debt skill greps `grep -rnE '(#|//) ?ponytail:' .` and builds a ledger row per hit: `<file>:<line> — <what was simplified>. ceiling: <the limit named>. upgrade: <the trigger to revisit>.`
- **File**: skills/ponytail-debt/SKILL.md, Lines 35-36 — "any `ponytail:` comment that names no upgrade path or trigger gets a `no-trigger` tag, those are the ones that silently rot."
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 84-86 — ceiling-bearing comments verified per arm (global lock→per-account locks, no token TTL→add TTL, etc.).

## The Assumption

Ponytail externalizes its working memory of deferred decisions into the codebase itself, as `ponytail:` code comments, and assumes the agent can both (a) reliably *emit* a structured marker (ceiling + upgrade trigger) at the moment it takes a shortcut, and (b) later *grep and harvest* those markers into a coherent debt ledger. The codebase is treated as a durable, machine-readable store of agent intent that survives across sessions and context windows.

## Why This Is an Assumption

This is a deliberate choice to use the artifact (source code) as state rather than an external tracker (issues, a database, a session memory). It assumes comment markers are durable (survive refactors), parseable (a fixed `ponytail:` prefix the grep can find), and that the agent will discipline itself to write them at shortcut-time. A framework doubting this would route deferred work to an issue tracker or a project-management integration. Ponytail's bet is that in-code markers are lower-friction (no external system, visible at the point of the shortcut) and that a grep-based harvest is sufficient — accepting that markers can be deleted, drift, or be written inconsistently. The `no-trigger` tag exists precisely because the framework knows agents will sometimes write incomplete markers.

## Implications

- Debt tracking requires no external tooling or issue tracker — the codebase *is* the ledger.
- State persists across turns and sessions without any session-memory mechanism; re-reading the code reconstructs the deferred-decision set.
- The convention doubles as documentation: a future reader sees the simplification "as intent, not ignorance."
- Quality of the ledger is bounded by the discipline of marker-writing; the `no-trigger` flag surfaces under-specified markers but cannot recover never-written ones.

## Dependencies and Conflicts

### Depends On
- Agent reliably emits structured markers at shortcut-time (an output-discipline assumption)
- A code-first deliverable model where the code is the durable artifact

### Conflicts With
- Frameworks that externalize task/debt state to issue trackers or databases
- The zero-config / no-persistence stance of ponytail-help (which deliberately persists nothing) — debt is the one place ponytail *does* accumulate state, in-code

### Related Patterns
- Debt-ledger knowledge-accumulation pattern
- The `ponytail:` comment convention as a self-documenting shortcut marker

### Related Interceptions
- The `no-trigger` flag intercepts the slow-cascade of an unmarked shortcut "silently rotting" into permanent
- The ceiling/upgrade-path requirement intercepts the loss of the simplification's rationale

### Theory Linkage
- Serves the cascade-containment theory: a deferred shortcut is a latent debt that "later means never" unless made visible; in-code markers + harvest keep it surfaced and actionable.
