# Knowledge Base Consistency Report

**Date**: 2026-05-07  
**Trigger**: Post-integration scan after OpenSpec (`@fission-ai/openspec` 1.3.1) analysis (framework report `frameworks/open-spec.md`, review `reviews/open-spec-phase3.md`, `INDEX.md` updated).  
**Agent role**: consistency-checker (`agents/consistency-checker.md`).

---

## Health metrics (snapshot)

| Metric | Value |
|--------|------:|
| OpenSpec entries in `INDEX.md` | 31 assumptions, 33 patterns, 40 interceptions, 7 theories |
| `open-spec--*` files on disk | 111 (all listed in `INDEX.md`; **0 orphans**) |
| Broken `INDEX.md` link targets (non-HTTP) | **1** |
| Broken in-KB relative links (automated scan, excluding one benign `file.md` example in prose) | **85** unique broken `(source → target)` pairs |

Cross-reference density for OpenSpec improved with seven theory entries; those entries currently have systematic path bugs (see Critical).

---

## 1. Critical issues

### 1.1 Missing comparison document (INDEX + framework reports)

- **`INDEX.md`** links to `comparisons/superpowers-vs-get-shit-done.md`.
- **`frameworks/superpowers.md`** and **`frameworks/get-shit-done.md`** link to `../comparisons/superpowers-vs-get-shit-done.md`.
- **That path does not exist.**

**Present asset**: `comparisons/sp-gsd-bmad-sk-analysis.md` — a four-framework comparison (Superpowers, GSD, BMAD, Spec Kit). It does **not** substitute as the same document path; readers following INDEX/framework links get 404-equivalent behavior in the repo.

**Resolution options** (maintainer choice): add a stub/redirect note at the expected path, rename or symlink to the four-way doc with a short frontmatter explaining scope, or retarget all links to the existing file and adjust copy in INDEX to match.

### 1.2 OpenSpec theory entries: systematically broken relative links

All seven files under `theories/open-spec--*.md` use link targets as if they lived at the knowledge-base root (e.g. `assumptions/foo.md`, `patterns/...`, `interceptions/...`, `frameworks/bmad.md`). They actually live in `theories/`, so those targets resolve to non-existent paths such as `theories/assumptions/...`.

**Impact**: **83** broken relative links originating from OpenSpec theory files (verified by resolving each `](...)` target relative to its source file). Framework comparison tables inside those theories (links to `frameworks/*.md`) are broken for the same reason.

**Fix pattern**: prefix sibling paths with `../` (e.g. `../assumptions/open-spec--….md`, `../frameworks/spec-kit.md`).

### 1.3 Review document now stale relative to corpus

**`reviews/open-spec-phase3.md`** states that theory pillar entries for OpenSpec were out of scope / absent (e.g. “no `open-spec--` theory entries”). **`INDEX.md` now lists seven** `open-spec--` theory entries. The review also cites older assumption/pattern/interception counts than the current INDEX.

**Impact**: Misleading for anyone using the review as the authoritative coverage record. **Not** a logical contradiction in the analysis—documentation drift.

---

## 2. Cross-framework tensions (expected — investigation opportunities)

Per operating principles: disagreements **between** frameworks are valuable, not bugs. After OpenSpec integration, these axes are especially sharp for synthesis (OpenSpec vs Spec Kit vs BMAD vs Claude Code):

| Axis | Rough contrast |
|------|----------------|
| **Process gates** | OpenSpec: warn-not-block verify/archive, “dependencies as enablers not gates”; Spec Kit: constitution/checklist/implement gates; BMAD: HALT + checkpoint density; Claude Code: multi-layer verification and mode-specific locks. |
| **Compliance mechanism** | OpenSpec: schema + CLI JSON contract + format validation; Spec Kit: templates and caps; BMAD: persona + step-files + frozen tags; Claude Code: three-register compliance + Security Monitor. |
| **Context / rot ownership** | OpenSpec explicitly pushes context hygiene to the user/README; GSD/BMAD/Claude invest more in framework-side context architecture (files, compaction, Dream, etc.). |
| **Threat model** | OpenSpec documents notable absences (e.g. prompt injection) and operator-owned environment failures; Claude Code names injection and scope creep with heavier in-prompt countermeasures; Spec Kit relies heavily on constitution as drift defense. |
| **Multi-agent** | OpenSpec is single-agent + optional host `Task` handoff for sync; Superpowers/BMAD treat subagents as structural. |

**Within OpenSpec corpus**: No obvious **logical contradiction** between two assumptions was flagged in this pass; the framework report’s own “Embodied vs Contradicted” table (fluid slogans vs strict grammar/Zod) is *intentional* tension, already narrated in `frameworks/open-spec.md`, not an KB error.

---

## 3. Merge candidates / duplicate naming

- **Calibrated severity** appears twice at different taxonomy layers:  
  - `patterns/open-spec--cognitive--calibrated-severity-selection.md`  
  - `interceptions/open-spec--thought--calibrated-severity-selection.md`  
  Both draw from the same verify heuristic (`verify-change.ts`). This is **defensible** (pattern vs thought-interception slot) but creates duplicate maintenance and overlapping prose—consider cross-linking more explicitly or folding the interception into “delivery mechanism” notes on the pattern entry.

- **`patterns/open-spec--organizational--artifact-cascade-spec-driven-narrowing.md` vs Spec Kit’s artifact cascade entries**: same **name/ metaphor** across frameworks, different mechanisms—**not** a merge candidate; good candidate for a future **comparing-frameworks** note.

---

## 4. Taxonomy / naming

- OpenSpec organizational and economic domains are now populated (post-phase3 supplements); no strong **taxonomic drift** signal in this scan.
- **Naming**: `assumptions/open-spec--agent-capability--subagent-handoff-is-host-tool-capability.md` encodes the mechanism clearly; no clash with Superpowers/BMAD “subagent as primitive” entries—parallel entries are framework-scoped by prefix.

---

## 5. Staleness and minor notes

- **`reviews/open-spec-phase3.md`**: update counts and theory-pillar status when convenient.
- **`patterns/claude-code--organizational--dream-memory-consolidation.md`**: contains the literal fragment `[Title](file.md)` inside documentation of index entry format; automated link scanners may flag it—it is **illustrative text**, not an intended KB link.
- **OpenSpec framework report** (`frameworks/open-spec.md`): does not use `open-spec--` filename references in prose; relies on narrative—consistent, but fewer machine-verifiable cross-links to KB entries.

---

## 6. Recommended follow-ups (priority order)

1. Fix or replace **`comparisons/superpowers-vs-get-shit-done.md`** references (INDEX + two framework reports).
2. Repair **`../` relative paths** in all `theories/open-spec--*.md` files.
3. Refresh **`reviews/open-spec-phase3.md`** front matter / checklist to reflect theory entries and current INDEX counts.
4. Optional: resolve **calibrated severity** duplication strategy (keep both with clearer cross-refs, or consolidate).

---

## 7. Resolution status (KB maintenance pass, same date)

The following items from §1 and §6 were closed during Phase 4 integration:

| Original finding | Action taken |
|------------------|----------------|
| §1.1 Missing `comparisons/superpowers-vs-get-shit-done.md` | Stub file added at that path; it links readers to `sp-gsd-bmad-sk-analysis.md`. `INDEX.md` and existing framework-report links now resolve. |
| §1.2 Broken relative URLs in `theories/open-spec--*.md` | Evidence and comparison-table targets rewritten to use `../assumptions/…`, `../patterns/…`, `../interceptions/…`, `../frameworks/…` as appropriate. |
| §1.3 Stale `reviews/open-spec-phase3.md` | Post-review integration note appended documenting seven theory files and link convention. |
| §6 recommended follow-ups (items 1–3) | **Completed** as above. Item 4 (calibrated-severity dedup) remains **optional**. |

Updated health snapshot after fixes: **0** missing comparison paths for the stub target; OpenSpec theory files **should** resolve local sibling links (re-scan recommended before next major release).

---

*End of report.*
