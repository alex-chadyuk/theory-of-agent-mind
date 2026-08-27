# Pattern: Heavy Migration Investment for Legacy Users

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/legacy-cleanup.ts
- **Lines**: 16-60
- **Quote**:
> /**
>  * Legacy config file names from the old ToolRegistry.
>  * These were config files created at project root with OpenSpec markers.
>  */
> export const LEGACY_CONFIG_FILES = [
>   'CLAUDE.md',
>   'CLINE.md',
>   'CODEBUDDY.md',
>   ...
>   'AGENTS.md', // root AGENTS.md (not openspec/AGENTS.md)
>   'QWEN.md',
> ] as const;
>
> /**
>  * Legacy slash command patterns from the old SlashCommandRegistry.
>  * These map toolId to the path pattern where legacy commands were created.
>  */
> export const LEGACY_SLASH_COMMAND_PATHS: Record<string, LegacySlashCommandPattern> = {
>   'claude': { type: 'directory', path: '.claude/commands/openspec' },
>   ...
>   'codex': { type: 'files', pattern: '.codex/prompts/openspec-*.md' },
> };

### Additional Occurrences
- **`OpenSpec/src/core/legacy-cleanup.ts`** = **652 lines** (`wc -l`). Among the 5 largest files in `src/core/`, alongside `init.ts` (779), `update.ts` (727), `schema.ts` (~30KB), and `workspace.ts` (27KB).
- **`OpenSpec/docs/migration-guide.md`**: ~19 KB user-facing migration guide describing legacy-to-OPSX transition. The framework's longest pure-documentation file outside of `concepts.md`.
- **`OpenSpec/src/core/migration.ts`**: separate migration module — `migrateIfNeeded` ports pre-1.2 installs to the profile system. Called from `init.ts:47`.
- **`OpenSpec/src/core/profile-sync-drift.ts`** = 240 lines. Continuous-migration concern — detects when an existing project's installed workflow set drifts from the user's declared profile.
- **`OpenSpec/src/core/legacy-cleanup.ts:478-509`** (`buildRemovalsList`): explicit safety rule — "Config files like CLAUDE.md, AGENTS.md are NEVER deleted." Only OpenSpec-managed marker blocks are stripped. The framework spent code on the *negative space* of "what we promise not to touch."
- **`README_OLD.md`** kept in repo for historical reference — the framework's pre-OPSX README, preserved as migration evidence.

## Pattern Description

OpenSpec invests heavily — at least **~900 LoC across three modules** (`legacy-cleanup.ts` 652, `migration.ts` not measured but referenced in `init.ts:47`, `profile-sync-drift.ts` 240) plus a **19KB migration-guide.md** — in moving existing users from prior versions of OpenSpec to the OPSX skill+command architecture.

The migration investment has three components:

1. **Detect**: scan the user's project for legacy artifacts (`LEGACY_CONFIG_FILES` enumerates 8 root-level config files; `LEGACY_SLASH_COMMAND_PATHS` enumerates ≥27 per-tool legacy command patterns).
2. **Strip safely**: remove OpenSpec-managed marker blocks from user-authored config files (e.g., CLAUDE.md), but **never delete user-authored files**. Delete OpenSpec-managed slash command directories outright.
3. **Re-install**: `migrateIfNeeded` brings pre-1.2 profile-less installs onto the profile system; `update.ts` regenerates the install footprint to match the current profile.

The user only experiences this once (at the first `openspec init` after upgrade), but the framework carries the migration code permanently — it must continue to detect and clean up *every* prior version's artifacts indefinitely.

## Underlying Theory

The migration investment encodes three economic beliefs:

1. **Switching cost is the dominant adoption barrier for spec frameworks.** A user with an existing OpenSpec install (or a competitor's install) faces a real cost in cleaning up old artifacts manually — broken slash commands, stale config blocks in their CLAUDE.md, marker text the agent might still try to follow. By investing in automated detection-and-strip, OpenSpec lowers the cost of staying current with new versions and reduces the temptation to "stay on the old version because migration is painful."

2. **Brownfield-first applies to the framework's own users, not just their codebases.** OpenSpec's identity claim is brownfield-first ("Most software work isn't building from scratch — it's modifying existing systems," `concepts.md:24`). The legacy-cleanup machinery applies the same principle to the framework: existing users are the brownfield. Treating them well is part of the framework's identity, not just a product nicety.

3. **User-authored content is sacrosanct.** The "Config files like CLAUDE.md, AGENTS.md are NEVER deleted" rule (`legacy-cleanup.ts:481`) is encoded in code, not just docs. The framework spends code on the negative-space promise: it strips its own markers from user files but never the user's content. This is high-trust signaling — the cost of writing the safety rule and the cost of testing it are the framework's investment in user trust.

## Mechanism

### Structure
```
At openspec init (first time after upgrade):
  1. detectLegacyArtifacts(projectRoot):
     - Scan root for files in LEGACY_CONFIG_FILES (8 files)
     - For each tool in LEGACY_SLASH_COMMAND_PATHS (~27 entries):
       - Check directory path or glob pattern for OpenSpec-managed artifacts
     - Detect openspec/AGENTS.md (legacy workflow trigger)
     - Detect marker blocks (OPENSPEC_MARKERS) in any matched config file
  2. formatDetectionSummary(...) → present to user
  3. cleanupLegacyArtifacts(...):
     - For OpenSpec-managed slash command files/dirs: DELETE
     - For user-authored config files with OpenSpec markers: STRIP MARKERS, preserve file
     - For openspec/AGENTS.md (legacy workflow trigger): DELETE (it's framework-managed)
  4. migrateIfNeeded(...) → port pre-1.2 installs to profile system
  5. install current OPSX skills + commands per current profile
```

### Enforcement
- `buildRemovalsList` (line 486) and `buildUpdatesList` (line ~516) are **structurally separated** — the type system enforces that user-authored config files cannot accidentally end up in the removals list.
- Each detection rule has a corresponding test fixture (`OpenSpec/test/core/`).
- The user is shown a confirmation prompt before any cleanup happens; the migration is opt-in per-project (though strongly recommended).

### Variations
- **Profile-sync drift** (`profile-sync-drift.ts`) is a *continuous* migration mechanism — it detects when a project's installed workflow set drifts from the user's declared profile (e.g., user changed profile globally but didn't run `openspec update`).
- **Per-tool legacy patterns** vary in detection logic: directory-based tools (claude, codebuddy, qoder, lingma, crush, gemini, costrict) check for whole-directory presence; file-based tools (cursor, windsurf, kilocode, etc.) use glob patterns. The variation is what `legacy-cleanup.ts` spends LoC on.

## Cross-References

### Relies On Assumptions
- That existing users are willing to run `openspec init` after upgrading (the migration is gated on this command — pure `npm install -g` upgrade doesn't trigger detection)
- That detection rules can be exhaustively enumerated for every prior version's artifact pattern (true so far; requires ongoing maintenance for every new tool added in future)
- That marker-block stripping is a safe operation on user-authored config files (relies on markers being unique enough to identify only OpenSpec content)

### Protected By Interceptions
- "Config files like CLAUDE.md, AGENTS.md are NEVER deleted" (`legacy-cleanup.ts:481, 506`) — code-level safety rule that protects user-authored content
- Confirmation prompt before any deletion (per docs/migration-guide.md) — user-attention gate before destructive action
- Marker-block stripping uses a dedicated utility (`removeMarkerBlock` in `utils/file-system.ts`) — single-source-of-truth for the strip logic

### Composes With Patterns
- `open-spec--economic--per-tool-format-shim-investment` (legacy-cleanup uses the same per-tool registry pattern as command-generation/adapters; the legacy/current adapter sets are kept in symmetry)
- `open-spec--economic--profile-tunable-workflow-set` (migration aligns the existing project to the current profile system)
- `open-spec--cognitive--cli-mediated-ground-truth` (migration is the bootstrap-time analog of the always-query-CLI runtime pattern — derive truth from disk, don't trust state)

### Instances Across Frameworks
- **Spec Kit**: ships migrations between minor versions but lighter on automated cleanup. Users on `0.3.x → 0.4.x` largely manage their own template files.
- **BMAD**: one-shot install/upgrade via the `.claude-plugin/marketplace.json` flow; the platform handles re-install. Less per-tool legacy-detection investment.
- **Claude Code**: handles its own backward compatibility internally; users don't hand-edit Claude Code's install footprint.
- **Get-Shit-Done**: minimal migration investment; users on older versions are expected to migrate manually.

OpenSpec's migration investment is **the heaviest** in the analyzed framework set, both in absolute LoC (~900 lines) and in scope (8 config files × 27 tools detection matrix). This investment is the framework's identity-level commitment to brownfield treatment of its own users.

### Theory Linkage
This is OpenSpec's `compliance-theory` extended to existing-state remediation: structure-based discipline at the upgrade boundary, with explicit safety rules around what *not* to touch. It also expresses an `error-theory` that worries about silent legacy-artifact corruption (an old slash command file that the agent still finds and tries to follow) — and answers structurally rather than via prompt warning.

## Economic Attributes
- **Cost Tier**: medium-high (one-time per-user; permanent maintenance burden for the framework). The user pays once, in attention, during the first init after upgrade. The framework pays continuously, in the maintenance of the detection registry as new tools are added and old patterns deprecate.
- **When to Skip**: A new user (no prior OpenSpec install) bypasses the detection cost — `detectLegacyArtifacts` returns empty, cleanup is no-op. The framework still loads the code, but the user-facing cost is zero.
- **Tradeoff**: Gains low-friction upgrades for existing users (no manual cleanup of stale slash commands or marker blocks), preservation of user-authored content (CLAUDE.md and friends are never deleted), and brownfield-first credibility extended to the framework's own user base. Sacrifices ~900 LoC of permanent maintenance burden (every new tool requires extending `LEGACY_SLASH_COMMAND_PATHS`; every legacy-pattern change requires updating detection rules), increased install-time complexity (`init.ts` is 779 LoC partly because of legacy detection orchestration), and ongoing technical debt (`legacy-cleanup.ts` will keep growing as more pre-OPSX patterns accumulate over time).
