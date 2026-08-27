# Interception: `ponytail-debt` Grep Forces Consultation of Deferred Shortcuts

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: Deferred decisions silently rotting — the `ponytail:` shortcuts scattered across a codebase are never revisited, so "later" becomes "never" and a known-ceiling shortcut (global lock, O(n²) scan) quietly becomes a permanent liability nobody re-evaluates
- **Delivery Mechanism**: structural-constraint (grep-based harvest skill)

## Source Evidence

- **File**: skills/ponytail-debt/SKILL.md
- **Lines**: 11-38
- **Quote**:
> Every deliberate ponytail shortcut is marked with a `ponytail:` comment naming
> its ceiling and upgrade path. This collects them into one ledger so a deferral
> can't quietly become permanent.
> [...]
> Flag the rot risk: any `ponytail:` comment that names no upgrade path or
> trigger gets a `no-trigger` tag, those are the ones that silently rot.

## The Interception

### Trigger
The user invokes `/ponytail-debt` (or "what did ponytail defer", "list the shortcuts"). On-demand consultation, not always-on.

### Redirect
Grep the repo for `ponytail:` markers and build a ledger — one row per marker: `<file>:<line> — <what was simplified>. ceiling: <limit>. upgrade: <trigger>.` Markers with no named upgrade trigger get a `no-trigger` tag. The redirect forces the agent (and user) to look at the full set of deferred decisions at once, converting scattered invisible shortcuts into a single reviewable list.

### Mechanism
Structural — a grep over comment markers (`grep -rnE '(#|//) ?ponytail:' .`, skipping node_modules/.git/build), parsing the `ponytail: <ceiling>, <upgrade path>` grammar into ledger rows. The comment prefix requirement keeps prose-mentions of the convention out of the ledger. Output ends with a count (`<N> markers, <M> with no trigger`). Optionally persists to `PONYTAIL-DEBT.md`. One-shot, changes nothing (debt SKILL.md:40-43).

## Failure Mode Analysis

### What Goes Wrong Without This
The codebase accumulates `# ponytail: global lock, per-account locks if throughput matters` comments that nobody ever acts on. Throughput grows, the global lock becomes a bottleneck, and the upgrade trigger that was written down is never checked. "Later means never" (debt SKILL.md:5). The deferred-decision record exists in-code but is never aggregated or reviewed, so it has no operational effect.

### How Common Is This Failure
The framework treats deferred-shortcut rot as the inevitable fate of unmanaged TODOs — the entire skill exists to counter it. The `no-trigger` flag specifically targets the worst case: a shortcut with no revisit condition, which "silently rots" with certainty.

### Model Specificity
Model-independent for the grep/parse; the ledger interpretation is a simple instruction-following task.

## Layering

### Layer Depth
First-order attention-director (on-demand). It is the *consumer* of the `ponytail:` comment convention — the comment marks intent at write time, this skill harvests it at review time. Cross-time defense chain: ladder produces shortcut → comment marks it → debt-grep surfaces it → no-trigger flag escalates the rotting ones.

### Related Interceptions
- `ponytail--behavioral-guardrail--mark-simplifications-with-ponytail-comment` (the convention that produces the markers this consumes)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the ceiling the markers preserve)

### Guards Pattern
Guards the debt-ledger knowledge-accumulation pattern; makes deferred decisions auditable and actionable rather than write-only.

### Based On Assumption
Deferred decisions recorded only as scattered in-code comments are operationally invisible; they must be periodically aggregated and reviewed or they rot into permanence. A shortcut with no upgrade trigger is the highest rot risk and must be flagged distinctly. The convention's value is only realized by a harvesting step.

## Effectiveness

### Evidence of Effectiveness
The convention's downstream half — v4-hardening verified every ceiling-bearing marker named its upgrade path (results/2026-06-12-v4-hardening-vs-caveman.md:82-85), and the "Reviewability" win (:90-92) credits exactly this auditability. The `no-trigger` flag operationalizes rot-detection. No metric measures whether users actually run the audit, so its real-world effect depends on adoption.

### Potential Weaknesses
On-demand, not enforced — nothing prompts the user to run it, so a never-invoked ledger has zero effect (the rot it's meant to prevent happens if no one looks). Grep finds only the comment prefixes the stack uses (debt SKILL.md:21). A `no-trigger` marker is only flagged, not fixed. The skill reads and reports; it cannot act on the debt it surfaces.

### Comparable Approaches
This is formalized TODO/tech-debt harvesting. AI-SDLC tracks deferred work via async/rewake mechanisms and task state; ponytail's is a lightweight grep-and-ledger over an in-code convention — no task system, no persistence unless asked.
