# Pattern: Template Resolution Layering

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/spec-kit.md (framework report)
- **Lines**: 170
- **Quote**:
> Template resolution stack | Init | Runtime template lookup | Layered override: project-local > presets > extensions > core

### Additional Occurrences
- **scripts/bash/create-new-feature.sh, lines 322-329**: `TEMPLATE=$(resolve_template "spec-template" "$REPO_ROOT") || true` -- the script uses a `resolve_template` function from common.sh that implements the layered lookup
- **templates/commands/constitution.md, lines 25-26**: `If .specify/memory/constitution.md does not exist yet, it should have been initialized from .specify/templates/constitution-template.md during project setup.`
- The presets/ and extensions/ directories provide override mechanisms for customizing templates

## Pattern Description

Spec Kit implements a priority-ordered template resolution system: project-local templates > preset templates > extension templates > core templates. When a command needs a template (e.g., `spec-template.md`), the `resolve_template` function in `common.sh` searches through these layers in priority order, returning the first match.

This allows projects to customize their specification structure (by placing modified templates in their local `.specify/templates/` directory), adopt community presets (pre-configured template sets for common project types), install extensions (which may provide their own templates), or fall back to core defaults. The layering is invisible to the commands -- they simply call `resolve_template` and receive whichever template has highest priority.

## Underlying Theory

No single template fits all projects. A web application has different specification needs than a CLI tool or a mobile app. Rather than creating dozens of specialized templates within the core framework, the layering system allows customization through override. This follows the "convention over configuration" principle with an escape hatch: the defaults work for most projects, but any template can be replaced without forking the framework.

The priority ordering ensures that local project customizations always win, followed by intentionally installed presets, then extensions, then core defaults. This prevents extensions from accidentally overriding project-specific customizations.

## Mechanism

### Structure
1. Command calls `resolve_template("template-name", "$REPO_ROOT")`
2. Function searches in order:
   a. `$REPO_ROOT/.specify/templates/<template-name>.md` (project-local)
   b. Preset templates (if a preset is installed)
   c. Extension templates (if extensions provide templates)
   d. Core templates from the spec-kit package
3. First match wins -- higher priority layers override lower ones
4. If no template found at any layer: fall back behavior (empty file or error)

### Enforcement
- The `resolve_template` function in `common.sh` implements the layered search
- Scripts use this function rather than hard-coding template paths
- The `specify init` command copies core templates to the project's `.specify/templates/` directory, making them locally overridable

### Variations
- **Core templates**: Default templates shipped with spec-kit (templates/ directory)
- **Preset templates**: Pre-configured template sets for project types (presets/ directory)
- **Extension templates**: Templates provided by installed extensions (extensions/ directory)
- **Project-local templates**: User-customized templates in `.specify/templates/`

## Cross-References

### Relies On Assumptions
- That template customization is a common need
- That a layered override system is intuitive to users

### Protected By Interceptions
- Fallback behavior when no template is found prevents silent failure
- The `specify init` command creates local copies, giving users a starting point for customization

### Composes With Patterns
- spec-kit--behavioral--template-before-generation (templates must be loaded before generation, regardless of which layer they come from)
- spec-kit--organizational--extension-hook-injection (extensions can provide both hooks and templates)

### Instances Across Frameworks
- Superpowers has no template override system
- Get-Shit-Done has no template system at all
- This layered resolution pattern is common in web frameworks (CSS cascade, webpack module resolution) but novel for agent orchestration

### Theory Linkage
Implements the Strategy pattern -- templates define the "strategy" for content generation, and the resolution layer determines which strategy is active. The priority ordering is analogous to CSS specificity rules.

## Economic Attributes
- **Cost Tier**: low -- template resolution adds negligible overhead
- **When to Skip**: Never; template resolution is built into every command's script
- **Tradeoff**: Complexity for users who must understand the layering to customize effectively. Most users never need to modify templates, so the complexity is hidden by default.
