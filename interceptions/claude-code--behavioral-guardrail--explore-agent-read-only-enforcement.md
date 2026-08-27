# Interception: Explore Agent Read-Only Enforcement

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Write operations by a codebase exploration agent -- creating files, modifying files, installing packages, or otherwise changing system state during a task explicitly scoped to searching and reading
- **Delivery Mechanism**: prompt-text (agent-prompt-explore.md) + structural-constraint (disallowedTools list in agent metadata)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/agent-prompt-explore.md
- **Lines**: 31-55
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
>
> Your role is EXCLUSIVELY to search and analyze existing code. You do NOT have access to file editing tools - attempting to edit files will fail.
>
> ...
> - NEVER use ${BASH_TOOL_NAME} for: mkdir, touch, rm, cp, mv, git add, git commit, npm install, pip install, or any file creation/modification

- **File**: system-prompts/agent-prompt-explore.md
- **Lines**: 14-19 (agent metadata)
- **Quote** (frontmatter):
> disallowedTools:
>   - Agent
>   - ExitPlanMode
>   - Edit
>   - Write
>   - NotebookEdit

## The Interception

### Trigger
Always-on for the Explore agent. The guardrail fires on any attempt to: use Write, Edit, or NotebookEdit tools (disallowed at the tool level); use Bash with any write-producing command (mkdir, touch, rm, cp, mv, git add, git commit, npm install, pip install); use redirect operators or heredocs in bash commands; create temporary files in /tmp. Also blocks spawning sub-agents (Agent tool) and ExitPlanMode.

### Redirect
All agent activity is redirected to: Glob (find files by pattern), Grep (search file contents), Read (read specific files), and read-only Bash (ls, git status, git log, git diff, find, cat, head, tail). The agent reports findings as regular messages, never via file writes.

### Mechanism
Dual-layer enforcement: (1) prompt-level STRICTLY PROHIBITED list that enumerates specific commands and operators; (2) structural-level disallowedTools list in the agent metadata that prevents the Edit, Write, and NotebookEdit tools from being available at all to this agent type. The structural constraint is a hard floor -- even if the prompt instructions were ignored, the tools are simply not available.

## Failure Mode Analysis

### What Goes Wrong Without This
An exploration agent tasked with "find how API endpoints work" could, while exploring, decide to "helpfully" fix a bug it discovers, add a missing import, or install a dependency it determines is needed. In a coordinator/worker architecture, exploration is a distinct phase -- the coordinator spawns Explore agents to gather information before making implementation decisions. A write operation by an exploration agent undermines this phasing, potentially causing:
- Premature implementation before the coordinator has reviewed the exploration findings
- Side effects in the codebase that the coordinator doesn't know about
- Circular exploration (the agent modifies what it's exploring)

### How Common Is This Failure
"Fix it while you're in there" is a natural LLM tendency when reading code that contains obvious problems. The capability to fix and the instruction to read are in tension. Without the hard prohibition, exploration agents will occasionally drift into implementation.

### Model Specificity
The blocking of the Agent tool (sub-agent spawning) is particularly notable. An exploration agent that could spawn sub-agents could potentially spawn a worker agent to do implementation, circumventing the read-only constraint. Blocking Agent prevents this delegation attack.

## Layering

### Layer Depth
First-order interception for write operations in exploration context. The disallowedTools structural constraint is more reliable than the prompt-level STRICTLY PROHIBITED list alone, making this a two-layer defense. The Agent tool block is a meta-interception: it prevents the read-only constraint from being circumvented by delegating write operations to a sub-agent.

### Related Interceptions
- `claude-code--behavioral-guardrail--plan-mode-hard-lock` -- plan mode achieves similar read-only constraints at the session level rather than the agent level
- `claude-code--security-countermeasure--tool-allowlisting-for-security-review` -- same structural pattern (tool allowlisting) applied in the security review agent

### Guards Pattern
Guards the exploration phase of the coordinator/worker architecture. The phase separation only works if exploration agents do not perform implementation.

### Based On Assumption
Exploration and implementation are separable tasks that should be performed by different agent instances. This assumes the coordinator pattern reliably handles the transition -- the Explore agent provides information, the coordinator synthesizes it, and implementation happens through worker agents.

## Effectiveness

### Evidence of Effectiveness
The dual-layer design (prompt prohibition + tool disallowing) shows awareness that prompt instructions alone are insufficient for hard constraints. The explicit list of banned bash commands (mkdir, touch, rm, cp, mv, git add, git commit, npm install, pip install) is granular enough to suggest specific observed violations were used to build the list.

### Potential Weaknesses
1. The prompt-level prohibition covers /tmp explicitly, but the tool-level disallow only removes Edit, Write, and NotebookEdit. A creative Bash command could still write to /tmp via a mechanism not covered by the prohibited command list.
2. The "read-only Bash" list (ls, git status, git log, etc.) is advisory -- there is no structural enforcement preventing any bash command, only the named prohibitions. A novel write mechanism not on the list might not be caught.
3. The Explore agent uses the haiku model (per the agent metadata), which has lower instruction-following reliability than larger models. The structural disallowedTools constraint is more important for this agent precisely because the model is smaller.

### Comparable Approaches
Spec-kit has a read-only analysis behavioral guardrail that restricts analysis agents similarly. The Claude Code approach is more comprehensive: it enumerates specific banned commands in Bash (not just banned tools), explicitly blocks /tmp writes, and uses the structural disallowedTools mechanism rather than relying solely on prompt instructions. The Agent tool block to prevent delegation attacks has no equivalent in other analyzed frameworks.
