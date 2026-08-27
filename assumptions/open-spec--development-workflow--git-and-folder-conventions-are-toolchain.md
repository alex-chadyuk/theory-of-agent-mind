# Assumption: Git Plus a Folder Convention Is the Authoritative Toolchain for Change History

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/archive-change.ts
- **Lines**: 71-83
- **Quote**:
> 5. **Perform the archive**
>
>    Create the archive directory if it doesn't exist:
>    ```bash
>    mkdir -p openspec/changes/archive
>    ```
>
>    Generate target name using current date: `YYYY-MM-DD-<change-name>`
>
>    **Check if target already exists:**
>    - If yes: Fail with error, suggest renaming existing archive or using different date
>    - If no: Move the change directory to archive
>
>    ```bash
>    mv openspec/changes/<name> openspec/changes/archive/YYYY-MM-DD-<name>
>    ```

### Supporting Evidence
- **File**: openspec/specs/openspec-conventions/spec.md, lines 39-63 — the canonical project structure: "openspec/ ├── specs/ ├── changes/ │ ├── [change-name]/ │ │ ├── proposal.md │ │ ├── tasks.md │ │ ├── design.md │ │ └── specs/ │ └── archive/ │ └── YYYY-MM-DD-[name]/".
- **File**: README.md, line 180 — "Conventional commits (one-line): `type(scope): subject`" — the project's own commit convention is documented there.
- **File**: openspec/specs/openspec-conventions/spec.md, lines 213-218 — review tooling: "GitHub PR diff view when changes are committed / Command line: `diff -u specs/[capability]/spec.md changes/[name]/specs/[capability]/spec.md` / Any visual diff tool comparing current vs future state". Git is named explicitly as the review medium.
- **File**: openspec/specs/openspec-conventions/spec.md, lines 271-274 — "When workspace reimplementation work is split across multiple active changes / THEN conventions SHALL allow those changes to remain flat siblings under `openspec/changes/` / AND dependency order MAY be documented in proposal prose until formal change stacking metadata is available". Folder layout is the workaround for missing dependency tooling.
- **File**: openspec/changes/IMPLEMENTATION_ORDER.md (per Phase 1 framework report) — "Manual stack ordering note (workaround for missing change-stacking metadata)" — confirms the convention-as-toolchain stance.

## The Assumption

OpenSpec assumes git plus filesystem conventions are the authoritative tooling for change history, branching, dependency, and review. The archive flow is literally `mv` to a `YYYY-MM-DD-<name>` folder; review is "GitHub PR diff" or `diff -u`; commit messages follow Conventional Commits; per-change folders carry their own state file (`.openspec.yaml`). There is no separate metadata DB, no SQLite, no remote service. The folder structure plus git is the system.

## Why This Is an Assumption

A framework that disbelieved this would either: (a) integrate with a backend (Kiro / IDE service), (b) require a separate metadata DB for cross-change dependencies, or (c) build a custom branching system. OpenSpec instead leans hard on git and folder conventions: each change is a folder, each archived change is a date-prefixed folder, the order is documented in proposal prose. This embeds the assumption that users have git installed, work in git-tracked projects, and accept folder-based history as adequate for human-readable archival.

## Implications

(1) **Cross-change dependencies live in prose.** `openspec/specs/openspec-conventions/spec.md:273-274` explicitly: "dependency order MAY be documented in proposal prose until formal change stacking metadata is available." This is openly acknowledged technical debt. (2) **Same-day archives can collide.** The `YYYY-MM-DD-<name>` naming means two archives of the same change name on the same day cannot coexist; the framework fails the second one with "Archive directory already exists" (archive-change.ts:78-80, 254-268). (3) **Date provenance is just folder name.** Archived changes don't carry their own creation/archive timestamps in metadata; the date is in the folder name. This is fragile to manual rename. (4) **No automated branching coordination.** Agents are not asked to coordinate via git branches; the framework operates on the working copy. (5) **Conventional Commits is recommended but not enforced.** README.md:180 only documents the convention; CI doesn't validate it. (6) **`.openspec.yaml` per-change** is a state file that "moves with the directory" (archive-change.ts:112) — schema is pinned to its starting schema even if the project default later changes.

## Dependencies and Conflicts

### Depends On
- Users have git installed and use it for review (the only review tooling OpenSpec documents is git-based).
- The host filesystem supports `mkdir -p` and `mv` — implicit Unix-shell assumption (Windows compatibility is mentioned in `openspec/config.yaml` rules but the archive path uses bash invocation as the canonical path).
- Cross-change dependencies stay simple enough to manage in prose.

### Conflicts With
- IDE-locked frameworks (Kiro) with their own change-tracking UI.
- Centralized-DB frameworks where archive isn't a `mv`.
- Workflows that require mid-archive transactional rollback (the `mv` is non-atomic on most filesystems for cross-device moves).

### Related Patterns
- Each-change-is-a-folder (organizational pattern)
- Date-prefixed-archive folder naming
- `.openspec.yaml` per-change schema pin
- Conventional commits as soft convention

### Related Interceptions
- "Preserve .openspec.yaml when moving to archive (it moves with the directory)" (archive-change.ts:112, 274) — anti-state-loss interception during the `mv`.
- "If yes: Fail with error, suggest renaming existing archive or using different date" (archive-change.ts:79, 254-268) — anti-overwrite interception when the `mv` target exists.

### Theory Linkage
- Reinforces an Externalization Theory toward `prosthetic-cognition`: history lives in folders, not in a DB.
- Connects to a Compliance Theory toward `structure-based` (folder convention enforced by archive code) but doesn't extend the structural enforcement to cross-change dependencies.
- Tension with a Quality Theory: archived changes' metadata fidelity depends on filesystem conventions surviving manual edits — a brittleness OpenSpec accepts in exchange for simplicity.
