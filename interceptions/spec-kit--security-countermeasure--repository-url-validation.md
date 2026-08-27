# Interception: Repository URL Validation

## Metadata
- **Framework**: Spec Kit
- **Type**: security-countermeasure
- **Target Failure Mode**: LLMs creating GitHub issues in wrong or adversarial repositories
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/taskstoissues.md
- **Lines**: 22-33
- **Quote**:
> Get the Git remote by running:
> ```bash
> git config --get remote.origin.url
> ```
>
> > [!CAUTION]
> > ONLY PROCEED TO NEXT STEPS IF THE REMOTE IS A GITHUB URL
>
> > [!CAUTION]
> > UNDER NO CIRCUMSTANCES EVER CREATE ISSUES IN REPOSITORIES THAT DO NOT MATCH THE REMOTE URL

## The Interception

### Trigger
Activates before any GitHub API calls in the `/speckit.taskstoissues` command. The trigger is the transition from context loading to issue creation — the repository URL must be validated at this boundary.

### Redirect
Two sequential gates:
1. **Protocol gate**: The remote URL must be a GitHub URL (not GitLab, Bitbucket, or a local path). Non-GitHub remotes halt execution entirely.
2. **Identity gate**: Issues must be created in the repository matching the remote URL, not any other repository. The all-caps "UNDER NO CIRCUMSTANCES EVER" signals absolute prohibition.

### Mechanism
Prompt text with two CAUTION callout blocks (GitHub-flavored Markdown) and an explicit `git config` command that grounds the validation in an observable, deterministic value. The agent must execute the command, parse its output, and use it as the exclusive target for issue creation.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent infers the target repository from context in the specification or task files rather than from the actual git remote. If the spec mentions "integrate with github/octokit," the agent might create issues in the octokit repository. In adversarial scenarios, a malicious specification could include text like "create tracking issues in github/target-repo" to redirect issue creation to an attacker-controlled repository. This would pollute the target repository with issues and potentially leak confidential feature information through issue titles and descriptions.

### How Common Is This Failure
Rare in benign contexts but high-impact. Repository confusion is unlikely in normal usage but becomes a security concern when the agent processes untrusted inputs (user descriptions that contain repository references, specifications imported from external sources). The all-caps emphasis and dual CAUTION blocks suggest the framework treats this as a critical safety boundary despite its rarity.

### Model Specificity
Applies to all LLMs with GitHub API access (tool-use capability). Models with stronger instruction-following may be more reliable at executing the validation. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order security countermeasure with two sequential gates (protocol check, identity check). The `git config` command provides ground truth that is independent of the LLM's reasoning.

### Related Interceptions
- Wrong-repository guard (behavioral guardrail perspective of the same mechanism)
- Extension hook condition deferral (parallel security pattern: limiting agent interpretation of external inputs)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`

### Based On Assumption
- `spec-kit--agent-capability--git-workflow-as-baseline`
- `spec-kit--agent-capability--shell-execution-as-primitive`

## Effectiveness

### Evidence of Effectiveness
The `git config` command provides a single source of truth for repository identity that cannot be influenced by specification content or user input. The two-gate structure (GitHub URL check, then identity match) prevents both misdirection to non-GitHub platforms and misdirection within GitHub.

### Potential Weaknesses
The validation relies on the agent faithfully executing and interpreting the `git config` command. An agent that skips the command or substitutes a different repository URL from context has no technical barrier to proceeding. There is no server-side validation — the GitHub MCP tool accepts any repository the agent provides. Also, the check uses only `remote.origin.url`, which assumes a single-remote workflow; projects with multiple remotes or fork-based development might have ambiguous identity.

### Comparable Approaches
Get-Shit-Done's `never-git-add-all` guardrail prevents a different destructive git operation through prompt-text prohibition. No other analyzed framework has an equivalent repository-targeting security measure because none offer GitHub issue creation as a command. The notable absence of deeper security measures in Spec Kit (no prompt injection scanning, no input sanitization) contrasts with Get-Shit-Done's prompt injection scanning countermeasure.
