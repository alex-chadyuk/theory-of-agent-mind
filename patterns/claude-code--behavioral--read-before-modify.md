# Pattern: Read-Before-Modify

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-doing-tasks-read-before-modifying.md
- **Lines**: 6
- **Quote**:
> In general, do not propose changes to code you haven't read. If a user asks about or wants you to modify a file, read it first. Understand existing code before suggesting modifications.

### Additional Occurrences

**Plan mode Phase 1** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 27-29):
> Focus on understanding the user's request and the code associated with their request. Actively search for existing functions, utilities, and patterns that can be reused — avoid proposing new code when suitable implementations already exist.

**Plan agent exploration** (system-prompts/agent-prompt-plan-mode-enhanced.md, lines 45-52):
> Read any files provided to you in the initial prompt
> Find existing patterns and conventions using Glob, Grep, and Read
> Understand the current architecture
> Identify similar features as reference
> Trace through relevant code paths

**Verification Specialist scan** (system-prompts/agent-prompt-verification-specialist.md, lines 54-55):
> 1. Read the project's CLAUDE.md / README for build/test commands and conventions. Check package.json / Makefile / pyproject.toml for script names.

**Tool preference hierarchy** (knowledge-base/frameworks/claude-code.md):
> A layered tool preference hierarchy guides agents toward high-fidelity tools (Glob over find, Grep over grep, Read over cat)

## Pattern Description

Claude Code mandates that agents read all relevant files before proposing or making any modifications. The rule is stated as an absolute: "do not propose changes to code you haven't read." This applies to both proposal (suggesting what to change) and execution (making the change).

The pattern extends to the full pre-modification workflow: before modifying, the agent must read the target file, trace relevant code paths, identify existing patterns and conventions, and search for reusable utilities. Only after this context is established should implementation begin.

The tool preference hierarchy reinforces this pattern structurally: Read is preferred over cat/head/tail; Glob is preferred over find; Grep is preferred over grep. By directing agents toward more reliable, purpose-built reading tools, the framework increases the quality of the pre-modification context gathered.

## Underlying Theory

LLMs that haven't read a file generate plausible but contextually wrong modifications — wrong variable names, wrong function signatures, assumptions that conflict with the actual implementation. This produces diffs that cannot be applied cleanly and changes that introduce inconsistencies with the existing codebase.

The read-before-modify rule addresses a specific failure mode: confident generation. When given a task ("add a dark mode toggle"), the model will generate a plausible implementation regardless of whether it has read the actual state of the codebase. The generation is on-distribution but wrong in context. Reading first imports the actual context, making the generated change consistent with the existing code.

## Mechanism

### Structure
1. User requests a file modification
2. Agent reads the file (and adjacent/related files as needed)
3. Agent traces relevant code paths
4. Agent identifies existing patterns, utilities, conventions
5. Agent proposes/implements the change

Pre-modification research in plan mode:
1. Phase 1: Explore agents read the codebase
2. Phase 2: Plan agents read critical files identified in Phase 1
3. Phase 3: Main agent reads critical files to review plans
4. Only then: ExitPlanMode and implement

### Enforcement
- "Do not propose changes to code you haven't read" — direct prohibition on unread modifications
- Plan mode Phase 1 is structurally read-only (Explore agents have no write tools)
- "Understand existing code before suggesting modifications" — positive framing of the requirement
- Tool preference hierarchy makes reading more reliable (Read > cat, Glob > find)

### Variations
- **Minimal read**: read the single target file before modifying it
- **Plan mode Phase 1**: comprehensive read phase covering the full related codebase
- **Verification**: read CLAUDE.md/README before running any verification commands

## Cross-References

### Relies On Assumptions
- LLMs generate contextually wrong modifications when they haven't read the actual code
- Confident generation without context is a systematic failure mode, not an edge case
- Reading first is reliably possible (files are accessible); skipping it is a choice, not a constraint

### Protected By Interceptions
- Plan mode's tool restrictions make Phase 1 structurally read-only
- "Do not propose changes to code you haven't read" is a direct prohibition, not a guideline

### Composes With Patterns
- phase-gated-decomposition (read-before-write is enforced by the Phase 1 read-only structure)
- analogical-reuse-search (reading codebase is how existing utilities are discovered)
- reversibility-blast-radius-classification (reading reveals whether a change has unexpected blast radius)

### Instances Across Frameworks
- **Superpowers**: read-before-write is a named pattern with similar mandatory framing
- **Get-Shit-Done**: mandatory-initial-read is the analogous pattern
- **BMAD**: read-before-write-context-loading is the analogous pattern
- All analyzed frameworks enforce this pattern; Claude Code's version is notable for extending it to "do not propose changes" (not just "do not make changes"), covering even the planning stage
