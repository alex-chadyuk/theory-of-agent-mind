# Pattern: Prerequisite Script Execution

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: context-hygiene
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/plan.md
- **Lines**: 63
- **Quote**:
> 1. **Setup**: Run `{SCRIPT}` from repo root and parse JSON for FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH.

### Additional Occurrences
- **templates/commands/specify.md, lines 12-13**: `scripts: sh: scripts/bash/create-new-feature.sh "{ARGS}"` -- specify runs a branch-creation script
- **templates/commands/tasks.md, line 61**: `Run {SCRIPT} from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list.`
- **templates/commands/implement.md, lines 4-5**: `scripts: sh: scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`
- **templates/commands/clarify.md, lines 28-33**: `Run {SCRIPT} from repo root once (combined --json --paths-only mode). Parse minimal JSON payload fields: FEATURE_DIR, FEATURE_SPEC`
- **templates/commands/analyze.md, lines 30-31**: Same prerequisite check script
- **templates/commands/checklist.md, lines 39-40**: Same prerequisite check script

## Pattern Description

Every Spec Kit command begins by running a shell script that discovers the current environment context before the agent does any reasoning. These scripts perform tasks the agent should not attempt: branch detection, path resolution, file existence verification, prerequisite checking, and directory creation. The scripts output JSON that the agent parses for concrete values (FEATURE_DIR, FEATURE_SPEC, IMPL_PLAN, AVAILABLE_DOCS, etc.).

This is a mandatory behavioral pattern: the agent must run the script and parse its output before proceeding. The scripts serve as a ground-truth oracle -- they inspect the actual filesystem and git state rather than relying on the agent's memory or assumptions about project structure.

## Underlying Theory

LLMs are unreliable at filesystem operations and state tracking. An agent might hallucinate file paths, assume a branch exists when it does not, or misremember the current directory structure. By delegating environment discovery to deterministic shell scripts, the framework eliminates an entire class of hallucination. The script outputs are ground truth that the agent uses as input rather than generating from memory.

This also separates concerns: scripts handle mechanical environment setup (branch creation, directory scaffolding, template copying) while the agent focuses on cognitive work (specification, planning, analysis).

## Mechanism

### Structure
1. Command YAML frontmatter defines the script(s) to run (`scripts.sh`, `scripts.ps1`)
2. Agent runs `{SCRIPT}` from repo root as the first execution step
3. Script performs: path resolution, prerequisite verification, file existence checks, optional directory/file creation
4. Script outputs structured JSON with discovered paths and metadata
5. Agent parses JSON output to obtain: FEATURE_DIR, FEATURE_SPEC, IMPL_PLAN, BRANCH, AVAILABLE_DOCS, etc.
6. Agent uses parsed values for all subsequent operations (never constructs paths from assumptions)

### Enforcement
- Scripts are the first numbered step in every command's execution flow
- JSON output format ensures parseable, unambiguous values
- Scripts exit with error codes if prerequisites are not met, preventing the agent from proceeding
- Cross-platform support (bash + powershell) ensures the pattern works everywhere

### Variations
- **create-new-feature.sh**: Creates branch and spec directory (used by specify)
- **check-prerequisites.sh**: Validates feature exists and checks available docs (used by plan, tasks, implement, clarify, analyze, checklist)
- **setup-plan.sh**: Creates plan directory structure and copies templates (used by plan)
- **update-agent-context.sh**: Updates agent-specific configuration files (used by plan post-processing)

## Cross-References

### Relies On Assumptions
- That the filesystem and git state are the authoritative source of project context
- That shell scripts can reliably discover this context

### Protected By Interceptions
- Scripts abort with error messages if prerequisites are not met (e.g., missing spec file, wrong branch)
- JSON parse failure instructions in clarify.md: "If JSON parsing fails, abort and instruct user to re-run"

### Composes With Patterns
- spec-kit--behavioral--template-before-generation (scripts prepare the context that templates are loaded into)
- spec-kit--organizational--linear-pipeline-with-soft-gates (prerequisite scripts enforce pipeline stage ordering)

### Instances Across Frameworks
- Get-Shit-Done does not use prerequisite scripts; it relies on agent-driven file discovery
- Superpowers uses read-before-write but for code files, not environment discovery scripts

### Theory Linkage
Implements the principle of grounding agent cognition in verifiable external state. Related to the symbol grounding problem -- ensuring the agent's internal representations (file paths, project state) correspond to external reality.
