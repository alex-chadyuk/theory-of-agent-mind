# Pattern: Deferred Workspace Investment (Design > Code, Right Now)

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: docs/concepts.md
- **Lines**: 52-56
- **Quote**:
> ## Coordination Workspaces
>
> Workspace support is under active development and is not ready for use yet. Do not build external automation, integrations, or long-lived workflows on top of workspace behavior; the commands, state files, and JSON output can change at any point.

### Additional Occurrences
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_DIRECTION.md`** = 11,063 bytes — full product direction document (build order, north star, anti-patterns, "Implementation Discipline" section).
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_START_HERE.md`** = 1,661 bytes — fresh-agent entry point.
- **`OpenSpec/openspec/explorations/workspace-architecture.md`** = 33,095 bytes.
- **`OpenSpec/openspec/explorations/workspace-roadmap.md`** = 10,016 bytes.
- **`OpenSpec/openspec/explorations/workspace-user-journeys.md`** = **52,854 bytes** (the largest single design doc in the framework).
- **`OpenSpec/openspec/explorations/workspace-ux-simplification.md`** = 11,893 bytes.
- **Total workspace design surface**: ~120,000 bytes of design docs (~120KB across 6 files).
- **`OpenSpec/openspec/specs/workspace-foundation/spec.md`**, **`workspace-links/spec.md`**, **`workspace-open/spec.md`** — three capability specs (in addition to design docs).
- **`OpenSpec/openspec/changes/workspace-reimplementation-roadmap/`**, **`workspace-apply-repo-slice/`**, **`workspace-change-planning/`**, **`workspace-verify-and-archive/`** — 4 active change folders dedicated to workspace.
- **`OpenSpec/src/commands/workspace.ts`** = 27,406 bytes; **`OpenSpec/src/core/workspace/foundation.ts`** = 15,718 bytes; **`open-surface.ts`** = 6,259 bytes; total workspace **code**: ~50KB across 5 files.
- **Ratio**: design surface (~120KB) is **~2.4×** the code surface (~50KB). Among the largest design-vs-code asymmetries in the framework.
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_DIRECTION.md:416-444`** ("Implementation Discipline"): "Build only the next user-visible step. … Avoid starting with internal abstractions unless they are required for the next user-visible capability. **Do not start with**: Target metadata machinery, Materialization, Adapter abstractions, Branch orchestration, Worktree orchestration, Multi-repo apply."

## Pattern Description

OpenSpec is investing **heavily in design** for multi-repo workspace support but **lightly in shipped code**. The asymmetry is intentional and explicitly documented:

| Surface                         | Investment                                                              | Status            |
|---------------------------------|-------------------------------------------------------------------------|-------------------|
| User journeys (53KB)            | Heaviest single design doc in framework                                 | Document complete |
| Architecture (33KB)             | Detailed multi-repo, link, materialization model                        | Document complete |
| Roadmap (10KB) + UX simp (12KB) | Sequenced build order, simplification targets                            | Document complete |
| Reimplementation Direction (11KB) | "Build only the next user-visible step" discipline manifesto         | Active           |
| `START_HERE.md` (1.6KB)         | Fresh-agent on-ramp                                                      | Live              |
| Capability specs                | 3 specs (workspace-foundation, workspace-links, workspace-open)         | In `openspec/specs/` |
| Active change folders           | 4 changes (workspace-apply-repo-slice, workspace-change-planning, etc.) | In `openspec/changes/` |
| **Shipped code**                | ~50KB across `src/commands/workspace.ts` + `src/core/workspace/`        | **Marked unstable** |

The framework's user-facing message is **"don't use this yet"** (`docs/concepts.md:54`: "Do not build external automation, integrations, or long-lived workflows on top of workspace behavior") despite the substantial code already in `src/`. The maintainers are explicitly choosing to *think hard before shipping hard* — and to publicly mark the shipped subset as unstable so external dependencies don't form on it.

## Underlying Theory

OpenSpec's deferred-workspace investment encodes three economic principles:

1. **Design rework is cheap; code rework is expensive (especially API-shape rework).** Workspace introduces multi-repo coordination — a category that touches link names, state files, JSON contracts, and per-repo apply orchestration. The cost of getting any of these wrong and shipping them is months of compatibility-shim maintenance. The cost of writing 120KB of design docs and exploring the shape is comparatively trivial. The framework spends design tokens to avoid spending compatibility tokens later.

2. **Self-discipline interceptions exist for the framework's own implementing agents.** `WORKSPACE_REIMPLEMENTATION_DIRECTION.md:435-442` explicitly enumerates what NOT to start with: "Target metadata machinery, Materialization, Adapter abstractions, Branch orchestration, Worktree orchestration, Multi-repo apply." This is an anti-over-engineering interception aimed at the framework's own contributors (or coding agents) who would naturally start with abstractions. The framework spent docs-time encoding the discipline that prevents premature implementation.

3. **Brownfield-first applies to the framework's own future.** Workspace is a multi-repo extension of the existing single-repo flow. The framework's identity claim ("brownfield-first") would be undermined if workspace shipped as a parallel-but-incompatible second product. The design docs spend pages on "workspace = durable planning home" and "workspace visibility is not change commitment" precisely to ensure workspace fits into the existing mental model rather than fragmenting it.

The framework is willing to ship 50KB of code while marking it as unstable — accepting that some users may be tempted to use it — because the alternative (rushing to stability) would foreclose better designs that the 120KB of explorations are still surfacing.

## Mechanism

### Structure
The investment flows through three layers, in order:
1. **Explorations** (`openspec/explorations/workspace-*.md`): unstructured long-form design notes, including 53KB of user journeys
2. **Specs and active changes** (`openspec/specs/workspace-*/spec.md`, `openspec/changes/workspace-*/`): formalized into the framework's own spec system
3. **Code** (`src/commands/workspace.ts`, `src/core/workspace/`): partial implementation, marked unstable

The framework dogfoods itself: workspace is being reimplemented through OpenSpec's own change-proposal flow. This compounds the design investment with framework-validation investment (proves OpenSpec can manage its own non-trivial multi-month feature).

### Enforcement
- **`docs/concepts.md:54`** publicly marks workspace as unstable — primary user-facing interception
- **`WORKSPACE_REIMPLEMENTATION_DIRECTION.md:416-444`** (Implementation Discipline section) — interception aimed at contributors
- **`START_HERE.md`** as the fresh-agent on-ramp — ensures any agent picking up the work reads the direction doc first

### Variations
- **Repo-local OpenSpec is stable**; workspace is the only major surface marked unstable. The asymmetry is deliberate — keep the proven path stable, treat the new path as exploratory.
- **The 4 active change folders for workspace** are the framework's own commitment to incremental, user-visible-first implementation. Each is scoped to one user-facing capability (planning, apply-repo-slice, verify-and-archive).
- **The framework itself uses the `enablers, not gates` philosophy on workspace**: shipped code exists, but is *enabled* (you can use it) without being *gated* (we don't promise stability). The same philosophy that animates verify-as-non-blocking applies to workspace-as-unstable.

## Cross-References

### Relies On Assumptions
- That users will read the unstable warning in `concepts.md` and not depend on workspace APIs
- That the maintainer team can sustain the discipline of "build only the next user-visible step" against the natural pull toward abstraction-first implementation
- That the 120KB of design surface will result in better code than 50KB of "ship and iterate" would

### Protected By Interceptions
- `concepts.md:54` "Do not build external automation, integrations, or long-lived workflows" — public warning
- `WORKSPACE_REIMPLEMENTATION_DIRECTION.md:416-444` "Implementation Discipline" — anti-over-engineering interception
- The 4 active change folders enforce a one-user-visible-step-at-a-time roadmap

### Composes With Patterns
- `open-spec--economic--asymmetric-rigor-schema-over-process` (workspace's design-heavy investment is consistent with the framework's overall "spend on the deterministic-correctness layer, not the fluid-process layer")
- `open-spec--economic--migration-investment-for-legacy-users` (workspace will eventually require migration; the design is laying groundwork for that without writing code yet)

### Instances Across Frameworks
- **Spec Kit**: the constitution-and-template architecture is similarly design-first, but Spec Kit ships its full template surface and iterates on it. OpenSpec is more "design until ready" than "ship and refactor."
- **BMAD**: ships features as separate skill packs (Quick Flow, Full Lifecycle, etc.) — design and code arrive together. Less deferred-investment pattern.
- **Claude Code**: deferred features are typically internal (not visible to users) — workspace-style "shipped but unstable" is closer to Claude Code's experimental-flag pattern but with much heavier public design docs.
- **Get-Shit-Done**: features ship to live use; less of the "publish docs, defer code" pattern.

OpenSpec is the **only analyzed framework** with a >2× design-to-code ratio for an actively-developed feature.

### Theory Linkage
This pattern is the deferred-investment counterpart to `open-spec--economic--asymmetric-rigor-schema-over-process`. The framework spends rigor where rigor is cheap (design docs) and defers spending where it would be expensive to undo (shipped APIs). Combined with the "Implementation Discipline" anti-over-engineering interception, this is a `quality-theory` position: outcome-correct via design exploration, even at the cost of slower shipping.

## Economic Attributes
- **Cost Tier**: high (design — 120KB across 6 files plus 7 specs/changes), low-medium (shipped code — ~50KB marked unstable)
- **When to Skip**: A user who doesn't need multi-repo coordination ignores workspace entirely with zero cost. The investment is borne by maintainers, not users. New users adopting OpenSpec for single-repo work see no overhead.
- **Tradeoff**: Gains better-designed eventual-shipped-code (120KB of exploration before 50KB of stable code is the inverse ratio of typical "ship-and-iterate" frameworks), explicit anti-over-engineering discipline (the "Implementation Discipline" doc is an interception aimed at the framework's own future implementers), and brownfield-compatible workspace shape (workspace will fit into the existing OpenSpec mental model rather than fragmenting it). Sacrifices time-to-market (workspace has been "in active development" for at least one major version cycle), maintainer attention (~120KB of design docs is real human-author time), and risk that some users build on the unstable code despite the warning (concepts.md cannot enforce the warning at the API layer).
