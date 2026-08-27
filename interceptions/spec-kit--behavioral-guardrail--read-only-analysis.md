# Interception: Read-Only Analysis

## Metadata
- **Framework**: Spec Kit
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLMs modifying files during analysis, corrupting artifacts before the user reviews findings
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/analyze.md
- **Lines**: 22-23
- **Quote**:
> **STRICTLY READ-ONLY**: Do **not** modify any files. Output a structured analysis report. Offer an optional remediation plan (user must explicitly approve before any follow-up editing commands would be invoked manually).

- **File**: templates/commands/analyze.md
- **Lines**: 179
- **Quote**:
> - **NEVER modify files** (this is read-only analysis)

## The Interception

### Trigger
Always-on during the `/speckit.analyze` command execution. Activates whenever the agent considers writing to any file, regardless of the reason (fixing a typo, correcting an inconsistency, updating a reference).

### Redirect
All modification impulses are redirected to the analysis report output. Instead of fixing issues directly, the agent documents them in a structured table with recommendations. Remediation requires explicit user approval and manual invocation of separate editing commands.

### Mechanism
Dual prompt-text enforcement: once in the Operating Constraints section near the top (line 22-23) and once in the Operating Principles section near the bottom (line 179). The user-approval gate ("user must explicitly approve") creates a mandatory human-in-the-loop step between analysis and action.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs with file-write access tend to "helpfully" fix issues they discover during analysis, silently modifying specs, plans, or tasks. This creates several problems: the user loses visibility into what changed, the analysis report becomes inconsistent with the actual file state, and automated fixes may introduce new errors. In the worst case, the agent resolves a CRITICAL constitution violation by silently weakening the constitution rather than flagging it.

### How Common Is This Failure
Moderately common. LLMs are predisposed to action over observation — when they identify a problem and have the tools to fix it, they prefer to fix it rather than merely report it. The dual-enforcement (top and bottom of the command) suggests a single mention was insufficient.

### Model Specificity
Applies to all LLMs with file-modification capabilities. More capable models (with stronger tool-use skills) may be more prone to this failure because they are more likely to attempt file writes unprompted. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order behavioral constraint. The user-approval gate adds a process-level defense beyond the prompt-text prohibition.

### Related Interceptions
- Constitution supremacy (the analyze command's read-only constraint prevents the agent from "fixing" constitution violations by modifying the constitution)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`

### Based On Assumption
- `spec-kit--user-interaction--user-as-pipeline-orchestrator`

## Effectiveness

### Evidence of Effectiveness
The explicit remediation offer ("Would you like me to suggest concrete remediation edits for the top N issues?") at the end of the analyze command (line 167-168) provides a controlled path from analysis to action, making the read-only constraint more palatable by clearly showing when and how modifications can occur.

### Potential Weaknesses
Enforcement is purely through prompt text — there is no technical mechanism (such as running in a sandboxed read-only filesystem) to prevent file writes. An agent that ignores the instruction can modify files freely. The dual-enforcement helps but cannot guarantee compliance.

### Comparable Approaches
BMAD separates analysis and modification through different agent personas (analyst vs. implementer). Get-Shit-Done uses checkpoint gates that pause for approval. Superpowers has announce-before-act behavior. Spec Kit's approach of marking an entire command as read-only is the most explicit.
