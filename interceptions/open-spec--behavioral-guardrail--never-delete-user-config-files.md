# Interception: NEVER Delete User Config Files (CLAUDE.md / AGENTS.md / etc.)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Destructive autopilot — when the legacy-cleanup migration runs, it could delete user-authored configuration files (CLAUDE.md, AGENTS.md, etc.) that happen to contain OpenSpec markers, treating them as framework-managed when in fact they are user property
- **Delivery Mechanism**: structural-constraint (encoded in TypeScript code, not just prompt text)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/legacy-cleanup.ts`
- **Lines**: 144-146
- **Quote**:
> /**
>  * Detects legacy config files with OpenSpec markers.
>  * All config files with markers are candidates for update (marker removal only).
>  * Config files are NEVER deleted - they belong to the user's project root.
>  *
>  * @param projectPath - The root path of the project
>  * @returns Object with all files found and files to update
>  */

- **File**: `src/core/legacy-cleanup.ts`
- **Lines**: 478-481
- **Quote**:
> /**
>  * Build list of files to be removed with explanations.
>  * Only includes OpenSpec-managed files (slash commands, openspec/AGENTS.md).
>  * Config files like CLAUDE.md, AGENTS.md are NEVER deleted.
>  *
>  * @param detection - Detection result from detectLegacyArtifacts
>  * @returns Array of objects with path and explanation
>  */

- **File**: `src/core/legacy-cleanup.ts`
- **Lines**: 506-509
- **Quote**:
>   // Note: Config files (CLAUDE.md, AGENTS.md, etc.) are NEVER in the removals list
>   // They always go to the updates list where only markers are removed

- **File**: `src/core/legacy-cleanup.ts`
- **Lines**: 165-167 (operative code enforcing the rule)
- **Quote**:
>       if (hasOpenSpecMarkers(content)) {
>         allFiles.push(fileName);
>         filesToUpdate.push(fileName); // Always update, never delete config files
>       }

## The Interception

### Trigger
Always-on inside `legacy-cleanup` execution paths. The trigger is the act of building the *removals* vs. *updates* lists in `buildRemovalsList` and `detectLegacyConfigFiles`. Any config file (CLAUDE.md, AGENTS.md, CLINE.md, ...) that has OpenSpec markers is detected; the trigger fires the moment the code decides whether the file goes into the deletion list or the marker-strip list.

### Redirect
Files that match LEGACY_CONFIG_FILES (lines 16-25) are *never* added to the removals list. They are routed to the updates list where only the marker block is stripped, leaving the rest of the file (user-authored content) intact.

### Mechanism
*Structural-constraint* delivery — this is one of the few OpenSpec interceptions encoded in TypeScript rather than prompt text. The `buildRemovalsList` function (lines 486-510) takes a `LegacyDetectionResult` and adds entries only from `slashCommandDirs`, `slashCommandFiles`, and `hasOpenspecAgents` — the user-config category is structurally absent from this function's input set. Even if a user invoked `legacy-cleanup` with hostile intent, there is no code path that adds CLAUDE.md to removals.

The *redundant comments* at lines 144-146, 478-481, and 506-509 are not the enforcement — the code structure is. The comments are documentation for future maintainers that this design is intentional and must not be "simplified" by collapsing config-file handling with command-file handling.

The `LEGACY_CONFIG_FILES` constant (lines 16-25) enumerates the protected list:
```
['CLAUDE.md', 'CLINE.md', 'CODEBUDDY.md', 'COSTRICT.md', 'QODER.md', 'IFLOW.md', 'AGENTS.md', 'QWEN.md']
```

The `LEGACY_SLASH_COMMAND_PATHS` map (lines 32-60) is the *complement* — files OpenSpec considers framework-managed and may delete. The two structures are mutually exclusive by construction.

## Failure Mode Analysis

### What Goes Wrong Without This
A migration script that detects "files with OpenSpec markers" and treats all matches as deletion candidates would silently destroy:
- The user's `CLAUDE.md` containing project-specific Claude Code configuration with an OpenSpec marker block.
- The user's root `AGENTS.md` containing project-wide agent rules with an OpenSpec marker block.
- Per-tool config files for any of the 8 supported tools.

These files are created by the user (sometimes hand-edited extensively) and contain irreplaceable configuration. Their loss would be:
- Silent (migration runs as part of `openspec init` upgrade flow without explicit per-file confirmation).
- Difficult to recover (only retrievable from git history if the user committed; otherwise lost).
- Trust-destroying for the entire OpenSpec adoption story.

The framework treats this as a structural concern rather than a prompt concern: *no agent or user can opt into this destructive behavior*. The structural absence of the deletion path is the protection.

### How Common Is This Failure
The structural treatment suggests the OpenSpec authors took it seriously enough to encode in code rather than prompt. Migration tools deleting user files is a documented pattern across the ecosystem (Bun's migration controversies, npm config migrations); the OpenSpec authors appear to have learned from these and pre-protected.

### Model Specificity
Not model-specific — this rule operates on the CLI side, not the LLM side. It protects against the framework's *own* destructive behavior, regardless of which agent (or no agent) invoked the migration.

## Layering

### Layer Depth
First-order structural interception. Effectively a *meta-interception* in the sense that it protects against the cleanup migration that itself was designed to remove framework artifacts — it ensures the cleanup tool cannot become a destructive escalation.

### Related Interceptions
- `open-spec--security-countermeasure--detection-then-confirm-migration` — the user-confirmation layer that adds another defense
- `open-spec--attention-director--continuity-capture-direction` — the broader pattern of preserving user-authored artifacts across sessions

### Guards Pattern
Guards the user-content-preservation pattern. OpenSpec's installation footprint must be removable without destroying user-authored config — this is what makes the framework safe to adopt and abandon.

### Based On Assumption
- Users hand-edit config files with content that exceeds OpenSpec's marker-bound region
- Marker-stripping is reversible (re-running init regenerates markers); file deletion is not
- A structural rule (code) is more reliable than a behavioral rule (prompt)

## Effectiveness

### Evidence of Effectiveness
- Three separate redundant comment blocks in `legacy-cleanup.ts` documenting the rule.
- Mutually-exclusive `LEGACY_CONFIG_FILES` and `LEGACY_SLASH_COMMAND_PATHS` data structures — the rule is enforced by data-structure design.
- The `removeMarkerBlock` utility (imported at line 9) provides the safe-edit primitive that replaces deletion.
- Test files in `test/core/legacy-cleanup.test.ts` (referenced in the framework report) almost certainly verify the rule.

### Potential Weaknesses
- The protected list is hard-coded (LEGACY_CONFIG_FILES). A future tool added to AI_TOOLS without an entry in this list could see its config file treated as framework-managed.
- The rule protects against *file deletion* but not *marker-block content destruction* — if the marker boundaries are corrupted, `removeMarkerBlock` could remove user content adjacent to (but not inside) the markers.
- The rule assumes the user did not place all their config inside the marker block. A user who naively placed their entire CLAUDE.md inside `<!-- OPENSPEC:START --> ... <!-- OPENSPEC:END -->` markers would lose everything.

### Comparable Approaches
- **Spec Kit**: `.specify/` directory is fully framework-managed; user edits are not anticipated, so no comparable rule.
- **BMAD**: install scripts respect existing files but don't have explicit user-content protection at this level.
- **Claude Code**: `claude-code--behavioral-guardrail--git-safety-protocol.md` is in the same defensive-design family but operates at the git layer rather than the file layer.
- **GSD**: legacy-cleanup is a near-cousin to GSD's "destructive-confirm" patterns; both treat destructive operations as needing structural protection beyond prompts.
