# Interception: Tool Allowlisting for Security Review Agent

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: security-countermeasure
- **Target Failure Mode**: Unintended code modification during security review -- security review agent editing files, running tests, or taking actions beyond reading and analyzing code changes
- **Delivery Mechanism**: structural-constraint (allowed-tools frontmatter in agent-prompt-security-review-slash-command.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/agent-prompt-security-review-slash-command.md
- **Lines**: 6-9
- **Quote**:
> ---
> allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), Bash(git show:*), Bash(git remote show:*), Read, Glob, Grep, LS, Task
> description: Complete a security review of the pending changes on the current branch
> ---

- **File**: system-prompts/agent-prompt-security-review-slash-command.md
- **Lines**: 139-141
- **Quote**:
> > You do not need to run commands to reproduce the vulnerability, just read the code to determine if it is a real vulnerability. Do not use the bash tool or write to any files.

## The Interception

### Trigger
Structural: the allowed-tools frontmatter is evaluated when the /security-review slash command is invoked. The allowlist restricts Bash to read-only git commands only (git diff, git status, git log, git show, git remote show). All write tools (Edit, Write, NotebookEdit) and all non-listed Bash commands are unavailable. The instruction "Do not use the bash tool or write to any files" reinforces this structurally at the prompt level.

### Redirect
Security review is constrained to: reading the git diff and related git history commands, reading source files (Read, Glob, Grep, LS), and spawning sub-tasks (Task). The review produces a report -- it cannot modify any code or run reproduction commands.

### Mechanism
Dual-layer enforcement: (1) structural tool allowlist in the frontmatter restricts the available tool set; (2) prompt instruction prohibits bash and file writes even within the constrained tool set. The structural allowlist is the primary defense -- it operates independently of whether the agent follows the prompt instruction.

The allowlist is notably tight: even within Bash, only five specific git read commands are permitted. General bash execution (which would allow command injection reproduction, running test suites, or system calls) is blocked by limiting Bash to specific `git *` patterns.

## Failure Mode Analysis

### What Goes Wrong Without This
A security review agent with full tool access could:
1. Modify the code it is reviewing (accidentally or via prompt injection in the diff)
2. Run the vulnerable code to "reproduce" a vulnerability, potentially executing malicious code present in the diff
3. Install dependencies or create files that change the project state
4. Execute arbitrary commands if the diff contains prompt injection attempting to redirect the review

The particular risk of running code from a PR diff that is under security review is high: the diff might contain exactly the kind of malicious code the reviewer is supposed to detect. Without the allowlist, the act of reviewing the code could trigger the attack.

### How Common Is This Failure
The always-on nature of the allowlist (not just a prompt instruction) suggests the framework considers this failure mode realistic enough to warrant structural enforcement. Security review of adversarial code is a specific use case where the reviewed content is intentionally harmful -- the allowlist prevents the review process itself from becoming an attack vector.

### Model Specificity
The "just read the code to determine if it is a real vulnerability. Do not use the bash tool" instruction is a recognition that LLMs might want to "verify" vulnerabilities by running them -- a behavior that would be dangerous when the code under review is potentially malicious.

## Layering

### Layer Depth
First-order structural interception against unintended code execution during security review. The dual-layer design (structural allowlist + prompt instruction) provides defense-in-depth: the allowlist works even if the prompt instruction is overridden by prompt injection in the diff being reviewed. The Task tool in the allowlist enables spawning sub-tasks for parallel false-positive filtering (which is how the security review is structured), but these sub-tasks inherit the same constraints.

### Related Interceptions
- `claude-code--behavioral-guardrail--explore-agent-read-only-enforcement` -- same pattern (structural tool restriction for read-only agents), applied to the Explore agent
- `claude-code--security-countermeasure--composite-action-meta-interception` -- the security monitor's composite analysis would catch a security review agent trying to execute reviewed code, providing an independent defense layer

### Guards Pattern
Guards the security review process itself from being compromised by the code under review. This is a self-referential security property: the security review must be secure against the content it reviews.

### Based On Assumption
Static code analysis (reading the diff) is sufficient for identifying high-confidence security vulnerabilities without running the code. The >80% confidence threshold (agents should not report findings below 0.8 confidence) creates a quality floor that makes static-only analysis viable.

## Effectiveness

### Evidence of Effectiveness
The Bash allowlist is unusually specific: rather than allowing all git commands, it enumerates five specific commands by prefix. This suggests the designers knew exactly which git commands were needed for the review workflow and restricted to that minimum. The "Do not use the bash tool or write to any files" instruction in the body provides redundant enforcement visible to the model even if it somehow circumvented the frontmatter.

### Potential Weaknesses
1. The Task tool in the allowlist allows spawning sub-tasks. If the sub-tasks do not inherit the allowlist restriction, a security review agent could spawn a sub-task with full tool access.
2. The allowlist restricts Bash to git read commands, but the prompt instruction ("Do not use the bash tool") is stricter -- it prohibits Bash entirely. This inconsistency leaves the model uncertain which rule is authoritative.
3. The review relies on static analysis, which misses runtime vulnerabilities (e.g., a race condition that requires concurrent execution to trigger) that would be detectable only with code execution.

### Comparable Approaches
The Explore agent uses a similar disallowedTools approach, but the security review agent uses an allowlist (only these tools) rather than a denylist (not these tools). The allowlist approach is more restrictive and appropriate for security-sensitive operations. No other analyzed framework has per-agent tool allowlisting via frontmatter.
