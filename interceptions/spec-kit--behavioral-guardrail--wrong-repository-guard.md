# Interception: Wrong-Repository Guard

## Metadata
- **Framework**: Spec Kit
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLMs creating GitHub issues in the wrong repository
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/taskstoissues.md
- **Lines**: 27-33
- **Quote**:
> > [!CAUTION]
> > ONLY PROCEED TO NEXT STEPS IF THE REMOTE IS A GITHUB URL
>
> > [!CAUTION]
> > UNDER NO CIRCUMSTANCES EVER CREATE ISSUES IN REPOSITORIES THAT DO NOT MATCH THE REMOTE URL

## The Interception

### Trigger
Activates during the `/speckit.taskstoissues` command before any GitHub API calls are made. The trigger is the comparison between the git remote URL and the target repository for issue creation. The guard fires if there is any mismatch or if the remote is not a GitHub URL.

### Redirect
Execution halts entirely. The all-caps "UNDER NO CIRCUMSTANCES EVER" language signals absolute prohibition with no override path. The agent must not create issues in any repository other than the one matching the current project's remote URL.

### Mechanism
Prompt text using GitHub-flavored Markdown CAUTION callout syntax (which renders with visual emphasis in GitHub's UI and many LLM interfaces). Two separate CAUTION blocks create sequential gates: first verify the remote is GitHub, then verify repository identity matches. The all-caps emphasis ("UNDER NO CIRCUMSTANCES EVER") uses the strongest imperative available in prompt text.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent creates issues in a repository that happens to be mentioned in the spec, plan, or tasks — or worse, in a repository from its training data. For example, if the spec mentions "integration with github/octokit," the agent might create issues in the octokit repository rather than the user's project. This is a destructive, potentially irreversible action that could pollute external repositories with invalid issues.

### How Common Is This Failure
Relatively rare but high-impact. The use of all-caps and dual CAUTION blocks suggests this failure, while not frequent, has catastrophic consequences. Creating issues in wrong repositories is a reputational and operational risk that cannot be easily undone (issues in public repos are visible to everyone).

### Model Specificity
Applies to all LLMs with GitHub API access. Models with tool-use capabilities may be more prone to this if they infer repository targets from context rather than explicit configuration. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order behavioral constraint. The dual-gate structure (GitHub URL check, then repository match check) adds a sequential verification layer within the same interception.

### Related Interceptions
- Read-only analysis guard (parallel concept: preventing destructive actions in the analyze command)
- Repository URL validation security countermeasure (same underlying mechanism from a security perspective)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation` (broader pattern of validating preconditions before action)

### Based On Assumption
- `spec-kit--agent-capability--shell-execution-as-primitive`
- `spec-kit--agent-capability--git-workflow-as-baseline`

## Effectiveness

### Evidence of Effectiveness
The explicit git command (`git config --get remote.origin.url`) provides a concrete verification step that the agent must execute before proceeding. This grounds the check in an observable, deterministic value rather than relying on the agent's memory or inference about which repository it's working in.

### Potential Weaknesses
The guard relies on the agent faithfully executing the git command and comparing its output. An agent that skips the command or misparses the output could proceed with the wrong repository. The guard also assumes a single remote ("origin") — projects with multiple remotes or fork-based workflows might have ambiguous repository identity. There is no programmatic enforcement (no script-level gate), only prompt-text instruction.

### Comparable Approaches
Get-Shit-Done's `never-git-add-all` guardrail is similar in preventing destructive git operations through prompt-text prohibition. No other analyzed framework has an equivalent repository-targeting guard because none offer GitHub issue creation as a command.
