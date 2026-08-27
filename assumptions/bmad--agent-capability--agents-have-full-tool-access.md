# Assumption: Agents Have Full Development Tool Access

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 269-277
- **Quote**:
> <!-- RED PHASE -->
> <action>Write FAILING tests first for the task/subtask functionality</action>
> <action>Confirm tests fail before implementation - this validates test correctness</action>
> <!-- GREEN PHASE -->
> <action>Implement MINIMAL code to make tests pass</action>
> <action>Run tests to confirm they now pass</action>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, Lines 39-42
> For **branch diff**: verify the base branch exists before running `git diff`. ... For **file list**: validate each path exists in the working tree. Construct `{diff_output}` by running `git diff HEAD -- <path1> <path2> ...`.

- **File**: src/core-skills/bmad-shard-doc/SKILL.md, Lines 40
> Execute command: `npx @kayvan/markdown-tree-parser explode [source-document] [destination-folder]`

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 237-244
> <action>Get last 5 commit titles to understand recent work patterns</action>
> <action>Analyze 1-5 most recent commits for relevance to current story</action>

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 36
> Run `scripts/analyze_sources.py --help` then run it with the source paths.

## The Assumption

BMAD assumes agents have access to a full development toolchain: file I/O (read, write, create, delete, rename), shell command execution (git, npx, test runners, linting tools), package managers (npm), and scripting runtimes (Python, Node.js). The dev-story workflow requires agents to write code, run tests, execute linting, and run the full test suite. The code review workflow requires git diff execution. The shard-doc skill requires npx command execution. The distillator requires Python script execution.

## Why This Is an Assumption

Not all LLM environments provide shell access or tool execution capabilities. Many chatbot interfaces, API endpoints, and even some IDE integrations operate in a read-only or text-only mode. The opposite assumption would be that agents operate in a sandboxed text-processing environment where they generate code but cannot execute it, requiring the user to run tests, check diffs, and execute build commands manually. Frameworks making that assumption would generate instructions for the user rather than executing commands directly.

## Implications

BMAD workflows are designed for autonomous execution: the dev agent writes tests, runs them, confirms they fail, implements code, runs tests again, confirms they pass, runs the full regression suite, and runs linting -- all without user intervention. This creates a deeply integrated development experience but makes the framework non-functional in environments without shell access. There are no fallback paths for missing tool access in the core development workflows (unlike Party Mode's --solo fallback for missing subagents).

## Dependencies and Conflicts

### Depends On
- Shell command execution is available to the agent
- Git is installed and the project is a git repository
- Test frameworks are installed and runnable
- npm/npx is available for package execution
- Python is available for script execution

### Conflicts With
- Read-only or text-only LLM environments
- Sandboxed environments without shell access
- Web-based LLM interfaces without tool integration

### Related Patterns
- Red-green-refactor TDD cycle executed by the agent
- Git-based diff construction for code review
- Shell-based document sharding via npx
- Script execution for analysis (analyze_sources.py)

### Related Interceptions
- None -- the framework does not provide fallback paths for missing tool access in development workflows

### Theory Linkage
- Autonomous agent execution requires full environment access
