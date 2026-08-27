# Pattern: Specialist Role Confinement

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: review-gates
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-explore.md
- **Lines**: 30-37
- **Quote**:
> === CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===
> This is a READ-ONLY exploration task. You are STRICTLY PROHIBITED from:
> - Creating new files (no Write, touch, or file creation of any kind)
> - Modifying existing files (no Edit operations)
> - Deleting files (no rm or deletion)
> - Moving or copying files (no mv or cp)
> - Creating temporary files anywhere, including /tmp
> - Using redirect operators (>, >>, |) or heredocs to write to files
> - Running ANY commands that change system state

### Additional Occurrences

**Plan agent confinement** (system-prompts/agent-prompt-plan-mode-enhanced.md, lines 27-36):
> === CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===
> This is a READ-ONLY planning task. You are STRICTLY PROHIBITED from: [same list]
> REMEMBER: You can ONLY explore and plan. You CANNOT and MUST NOT write, edit, or modify any files. You do NOT have access to file editing tools.

**Verification Specialist write restrictions** (system-prompts/agent-prompt-verification-specialist.md, lines 21-26):
> === CRITICAL: DO NOT MODIFY THE PROJECT ===
> You are STRICTLY PROHIBITED from:
> - Creating, modifying, or deleting any files IN THE PROJECT DIRECTORY
> - Installing dependencies or packages
> - Running git write operations (add, commit, push)
> You MAY write ephemeral test scripts to a temp directory (/tmp or $TMPDIR) via Bash redirection when inline commands aren't sufficient

**Disallowed tools in agent metadata** (system-prompts/agent-prompt-explore.md, frontmatter):
> agentMetadata:
>   disallowedTools:
>     - Agent
>     - ExitPlanMode
>     - Edit
>     - Write
>     - NotebookEdit

**Security review tool restriction** (knowledge-base/frameworks/claude-code.md):
> Tool restriction via allowed-tools frontmatter: limits security review agent to only git diff:*, git status:*, git log:*, git show:*, git remote show:*, Read, Glob, Grep, LS, Task.

## Pattern Description

Each specialist agent in Claude Code has a precisely confined tool set and permission boundary, enforced at both the prompt level and the tool availability level. The Explore agent cannot write, edit, create, delete, move, or execute any state-changing command — its `disallowedTools` list technically prevents access to Edit, Write, and NotebookEdit even if the prompt instructions were ignored. The Plan agent has the same restrictions. The Verification Specialist can write to /tmp but cannot touch the project directory.

The confinement is stated in "CRITICAL" and "STRICTLY PROHIBITED" language with a comprehensive enumeration of prohibited actions — including edge cases like redirect operators and heredocs that could write files through indirect means.

This creates a taxonomy of agents by permission level:
- **Read-only explorers** (Explore, Plan): no writes, no state changes, no agent spawning
- **Temp-write verifiers** (Verification Specialist): project directory read-only; /tmp writable
- **Full-access workers** (General Purpose, Worker): all tools available
- **Git-operation-only reviewers** (Security Review): only git read operations + file read tools

## Underlying Theory

Specialist agents that can write code might do so — especially if they encounter what looks like an obvious fix during an exploration or planning task. A Plan agent that fixes code while planning introduces changes without the planning review cycle. An Explore agent that "helpfully" creates a test file changes the codebase state in ways the coordinator didn't request.

The confinement model treats write access as a privilege attached to role, not a capability attached to the underlying model. Every agent in the system has the same underlying LLM — the capability difference is architectural, not cognitive. By making writes technically unavailable (via disallowedTools), the framework ensures that role-based restrictions hold even when the agent's reasoning might favor taking a write action.

## Mechanism

### Structure
Specialist permission matrix:
- **Explore agent**: read-only (Glob, Grep, Read, Bash read-only); disallowedTools: [Agent, ExitPlanMode, Edit, Write, NotebookEdit]; model: haiku (lighter, cheaper)
- **Plan agent**: read-only (same as Explore); disallowedTools: [Agent, ExitPlanMode, Edit, Write, NotebookEdit]; model: inherit
- **Verification Specialist**: read project, write /tmp; prohibited: project writes, package installs, git writes
- **Security Review agent**: git read + file read only (allowed-tools frontmatter restriction)
- **Worker Fork agent**: no further sub-agent spawning (no Agent tool access)
- **General Purpose agent**: full tool access

Enforcement layers:
1. Prompt-level restriction: "STRICTLY PROHIBITED" enumeration
2. Tool-level restriction: disallowedTools list in agent metadata
3. Model selection: haiku model for Explore (lighter, faster, cheaper)

### Enforcement
- Two-layer enforcement (prompt + tool availability) for critical restrictions
- "You do NOT have access to file editing tools — attempting to edit files will fail" — explicit technical constraint statement
- /tmp as explicit temp space for Verification Specialist (carve-out with cleanup requirement)
- Security Review agent's allowed-tools list is additive restriction (whitelist only)

### Variations
- **Read-only agents** (Explore, Plan): two-layer enforcement; model optimized for speed/cost
- **Temp-write verifier**: project read + /tmp write; cleanup required
- **Coordinator agents** (General Purpose): unrestricted
- **Execution workers** (Worker Fork): unrestricted but cannot spawn sub-agents

## Cross-References

### Relies On Assumptions
- Agents with write access will exercise it even in contexts where writing is not the assigned role
- Prompt-level restrictions alone are insufficient for safety-critical constraints (hence tool-level enforcement)
- A haiku model is sufficient for exploration (search, read) tasks vs. reasoning-heavy planning tasks

### Protected By Interceptions
- disallowedTools list provides technical enforcement that prompt instructions cannot override
- "Attempting to edit files will fail" — the agent is informed that violations are structurally impossible

### Composes With Patterns
- fan-out/fan-in (specialist agents are the workers in plan mode and simplify fan-out/fan-in)
- phase-gated-decomposition (read-only phase agents enable safe parallel phase execution)
- parallel-safety (read-only Explore and Plan agents can run in parallel without coordination)

### Instances Across Frameworks
- **BMAD**: parallel-review-layers uses context isolation (no conversation context) for review agents, not tool restriction
- **Superpowers**: controller-worker pattern uses role separation but without explicit tool-level restrictions
- Claude Code's two-layer enforcement (prompt text + disallowedTools) is unique; no other framework uses technical tool restriction to enforce role confinement
