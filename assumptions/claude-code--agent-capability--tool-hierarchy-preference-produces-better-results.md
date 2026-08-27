# Assumption: A Strict Tool Preference Hierarchy Produces Higher-Fidelity Results Than Flexible Tool Choice

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- From framework report describing tool description files:
> A layered tool preference hierarchy guides agents toward high-fidelity tools (Glob over `find`, Grep over `grep`, Read over `cat`) and reserves Bash for operations with no dedicated tool.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-explore.md, Lines 48-53
> - Use ${BASH_TOOL_NAME} ONLY for read-only operations (ls, git status, git log, git diff, find, grep, cat, head, tail)
> - NEVER use ${BASH_TOOL_NAME} for: mkdir, touch, rm, cp, mv, git add, git commit, npm install, pip install, or any file creation/modification

- **File**: system-prompts/agent-prompt-general-purpose.md, Lines 24-26
> Guidelines:
> - For file searches: search broadly when you don't know where something lives. Use Read when you know the specific file path.
> - For analysis: Start broad and narrow down. Use multiple search strategies if the first doesn't yield results.

- From framework report on Bash tool sub-descriptions:
> The Bash tool alone has 40+ sub-description pieces covering: Sandbox mode... Sleep command rules (6 rules, each a separate file)... Preference hierarchy over shell alternatives

## The Assumption

Claude Code assumes that dedicated tools (Glob, Grep, Read, Edit) produce better results than their Bash shell equivalents (find, grep, cat, sed), and that agents given a choice will default toward the worse options. The framework installs this preference hierarchy through tool descriptions that reserve Bash for operations that have no dedicated equivalent. This assumes that the quality difference between dedicated tools and shell commands is significant enough to warrant explicit enforcement — not just guidance.

## Why This Is an Assumption

The alternative assumption would be that agents correctly choose the best tool for each task without guidance — using Glob when glob-matching is appropriate and find when it's not. Claude Code's preference hierarchy implies agents either cannot make this judgment reliably or will default to familiar Bash commands out of training inertia. The 40+ sub-description pieces for Bash alone suggest the framework has found that agents need very detailed guidance to use Bash correctly rather than over-reaching with it.

## Implications

The tool preference hierarchy makes the framework's behavior highly Bash-tool-centric: every dedicated tool substitution (Read over cat, Grep over grep) represents a case where the framework designers decided the dedicated tool is better enough to enforce. The enforcement mechanism is not capability restriction (agents often still have Bash access) but instruction — the hope is that explicit preference guidance causes agents to reach for the right tool. If agents ignore the guidance and default to Bash, the quality difference (if any) appears in output fidelity.

## Dependencies and Conflicts

### Depends On
- Dedicated tools (Glob, Grep, Read) actually produce better results than Bash equivalents in practice
- Agents follow preference hierarchy instructions reliably
- The quality difference justifies the instruction overhead

### Conflicts With
- Minimal mode, which strips many ambient features — it's unclear whether tool preference hierarchy survives
- Environments with limited tool availability where Bash is the only option

### Related Patterns
- Explore agent's tool-preference guidelines
- General purpose agent's file search guidance

### Related Interceptions
- Explicit NEVER-use lists for Bash in specific contexts (Explore agent cannot use Bash for writes)

### Theory Linkage
- Tools as behavioral nudges: the framework uses tool availability and description to shape agent behavior without hard capability restrictions, relying on instruction-following rather than enforcement
