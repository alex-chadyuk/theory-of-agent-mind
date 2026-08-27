# Pattern: Profile-Tunable Workflow Set (Install-Time Rigor Dial)

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/profiles.ts
- **Lines**: 11-32
- **Quote**:
> /**
>  * Core workflows included in the 'core' profile.
>  * These provide the streamlined experience for new users.
>  */
> export const CORE_WORKFLOWS = ['propose', 'explore', 'apply', 'sync', 'archive'] as const;
>
> /**
>  * All available workflows in the system.
>  */
> export const ALL_WORKFLOWS = [
>   'propose',
>   'explore',
>   'new',
>   'continue',
>   'apply',
>   'ff',
>   'sync',
>   'archive',
>   'bulk-archive',
>   'verify',
>   'onboard',
> ] as const;

### Additional Occurrences
- **`OpenSpec/src/core/global-config.ts:11`**: `Profile = 'core' | 'custom'` and `delivery = 'both' | 'skills' | 'commands'`. Default profile is `'core'` (`global-config.ts:24`).
- **`OpenSpec/src/core/profiles.ts:42-50`** (`getProfileWorkflows`): "'core' profile always returns CORE_WORKFLOWS; 'custom' profile returns the provided customWorkflows, or empty array if not provided."
- **README.md:96-99**: "If you want the expanded workflow (`/opsx:new`, `/opsx:continue`, `/opsx:ff`, `/opsx:verify`, `/opsx:bulk-archive`, `/opsx:onboard`), select it with `openspec config profile` and apply with `openspec update`."
- **`OpenSpec/src/core/profile-sync-drift.ts`** (240 lines): drift detection for installed workflow set vs. configured profile — first-class concern that the install footprint stays consistent with the user's choice.
- **`OpenSpec/src/commands/config.ts`** (21 KB): `openspec config profile core|custom`, `openspec config workflows --add <id> --remove <id>` — explicit user-facing tunability surface.

## Pattern Description

OpenSpec ships **two profiles** that act as install-time rigor dials:

| Profile | Workflows installed (by default) | Implication                                                |
|---------|----------------------------------|------------------------------------------------------------|
| `core`  | `propose, explore, apply, sync, archive` (5 of 11) | Streamlined: one-step propose, one-step apply, archive with sync. No verify. No tutorial. No bulk-archive. |
| `custom`| user-selected subset of `ALL_WORKFLOWS` (1-11) | Power-user: pick exactly which skills to install. Default empty (user must add). |

The `core` profile **omits 6 workflows** that exist in source: `new` (multi-step change creation), `continue` (single-artifact creation), `ff` (loop-until-applyRequires), `verify` (8-step audit), `bulk-archive` (multi-change merge), `onboard` (11-phase tutorial). The framework's stance: these add value for power users but are *not the baseline experience*.

The dial operates at install time, not runtime. Switching profiles requires `openspec config profile <new>` followed by `openspec update`, which regenerates the on-disk skill+command files. The user pays for the level of process rigor they want; users on `core` literally do not have verify available as a slash command in their editor.

## Underlying Theory

The profile system encodes three beliefs:

1. **A new user's first 5 workflows must collapse the canonical loop, not expose all options.** `propose` collapses what would otherwise be a multi-step `new → continue/ff` flow. `apply` is the canonical implementation skill. `sync` and `archive` are mandatory cleanup. `explore` is the only "thinking" mode. The `core` set is exactly the minimum needed to complete one full propose-build-archive cycle. Anything beyond that is opt-in.

2. **Some workflows are valuable but not always-on.** `verify` (8-step audit) is high-investment but most users don't want a verification ceremony every change. `onboard` is an 11-phase tutorial — useful exactly once. `bulk-archive` is a power-user case (parallel changes touching same capability). `new`/`continue`/`ff` are the granular versions of `propose` for users who want explicit step control. Shipping these to *every* user as default would clutter the slash-command namespace and create choice paralysis.

3. **The framework should not assume rigor preferences.** "Process rigor is the user's choice" — same logic that produces non-blocking verify and warn-not-block archive, applied at the install layer. A user on `core` has implicitly chosen "I don't want verify"; a user on `custom` with verify added has explicitly chosen "I want verify." The framework respects both.

The default is `core` because the framework biases toward *less ceremony per default install*. Users who want more must opt in.

## Mechanism

### Structure
```
At openspec init:
  1. Determine global profile from ~/.config/openspec/config.json (default 'core')
  2. profileWorkflows = getProfileWorkflows(profile, customWorkflows)
     → 'core' returns ['propose', 'explore', 'apply', 'sync', 'archive']
     → 'custom' returns customWorkflows (or [])
  3. For each workflow in profileWorkflows:
     For each tool in installed_tools:
       Write skill (if delivery in [both, skills])
       Write command (if delivery in [both, commands])

At runtime:
  - profile-sync-drift detects when on-disk install set ≠ configured profile
  - openspec update re-syncs the install set
```

### Enforcement
- The `core` profile is **hardcoded** (`profiles.ts:14`) — it cannot be customized; users wanting variation must use `custom`.
- The `custom` profile is **fully composable** — any subset of `ALL_WORKFLOWS` is valid.
- Profile drift is **detected, not blocked**: `profile-sync-drift.ts` warns when the user's on-disk skills don't match their declared profile, but doesn't auto-correct. User must run `openspec update`.

### Variations
- **Per-project workflow filter**: while profile is global, the workflow filter (`openspec config workflows --add <id>`) is per-project — fine-grained tuning.
- **Always-installed workflows**: there are zero workflows that bypass the profile filter — even `apply` (the most fundamental implementation skill) is technically a profile choice. The `core` profile just guarantees it's there.
- The Phase 1 framework report claims `feedback` is "always installed" but inspection of `src/core/shared/skill-generation.ts:56-69` shows `getFeedbackSkillTemplate` is exported but **not** in `getSkillTemplates()` — the feedback skill is referenced in code but not actually installed by the standard pipeline in 1.3.1. (See `OpenSpec/src/core/templates/skill-templates.ts:20` for export; absent from install path.)

## Cross-References

### Relies On Assumptions
- That a 5-skill core set is enough for a new user to complete a real spec→implementation→archive cycle (validated by the dogfood: OpenSpec's own `openspec/changes/` directory shows propose+apply+archive being used heavily; verify and bulk-archive used rarely)
- That the user understands what they're opting into when they pick `custom` — the framework provides the workflow list but doesn't classify "rigor levels"
- That regenerating the on-disk install footprint via `openspec update` is acceptable friction for switching profiles

### Protected By Interceptions
- **`profile-sync-drift.ts` warnings** in `openspec config list` and `openspec update` — anti-drift attention-director
- **README guidance** explicitly enumerates which workflows are in expanded — anti-confusion guardrail

### Composes With Patterns
- `open-spec--economic--non-blocking-verify-investment` (verify is in expanded only — the profile system is the mechanism for verify being opt-in)
- `open-spec--economic--delivery-mode-tunability` (orthogonal axis — profile picks WHICH workflows; delivery picks how they're invoked)
- `open-spec--economic--bulk-archive-agentic-resolution-spend` (bulk-archive is the most expensive skill; profile gates it from default install)

### Instances Across Frameworks
- **Spec Kit**: ships all 7 commands always — no profile concept. Comparable to OpenSpec `custom` with all workflows added.
- **BMAD**: ships Quick Flow / Full Lifecycle / One-Shot as separate skill packs — closest analog to OpenSpec profiles, but BMAD's variants share workflows whereas OpenSpec's are strict subsets.
- **Claude Code**: mode-based (default/auto/plan/minimal/worker) — adjusts *behavior* at runtime; OpenSpec adjusts *install footprint* at install time.
- **Superpowers**: skill-based, no profile abstraction.

OpenSpec's profile system is the **only** install-time rigor-dial in the analyzed framework set.

### Theory Linkage
Operationalizes the `novelty-theory` axis at the install footprint level. New users get adaptive treatment via the `core` profile (less to learn, less to choose). Power users get full uniform treatment via `custom` (every option available). The framework treats user-novelty as a real variable and ships a configuration surface for it.

## Economic Attributes
- **Cost Tier**: low — the profile system itself is `~50 lines of code (`profiles.ts`) plus `~240 lines of drift detection`. Once shipped, profile selection costs nothing per call.
- **When to Skip**: Default `core` profile is the recommendation; users skip the expanded set unless they explicitly want it. Users who never run `openspec config profile custom` have permanently skipped 6 workflows with zero downside if those workflows aren't needed.
- **Tradeoff**: Gains tailored install footprint (a user gets exactly the workflows they want), reduced choice paralysis (5 commands, not 11), and explicit user-controlled rigor level (verify is an opt-in, not a default). Sacrifices feature discoverability (a user on `core` may not know verify exists; the README's mention is the only signal), profile-drift complexity (`profile-sync-drift.ts` exists specifically because mismatches between configured profile and on-disk install footprint are a real concern), and consistency-across-projects (one user's project may have verify; another may not — cross-project agent expectations vary).
