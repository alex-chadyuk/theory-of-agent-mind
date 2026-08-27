# Interception: Never Auto-Push to Remote

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM pushing code to remote repositories without human approval
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-05-present.md
- **Lines**: 10
- **Quote**:
> NEVER auto-push.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md
- **Lines**: 9
- **Quote**:
> No push. No remote ops.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md
- **Lines**: 10
- **Quote**:
> NEVER auto-push.

## The Interception

### Trigger
During implementation and presentation steps, when the LLM has made code changes and might attempt to push them to a remote repository.

### Redirect
The LLM must only create local commits. Pushing and pull request creation are offered as options the user must explicitly select. Step 3 goes further with "No remote ops" -- a blanket prohibition on any remote git operations during implementation.

### Mechanism
Short, absolute prohibition. "NEVER auto-push" is two words plus a modifier. "No push. No remote ops." uses staccato sentence fragments for maximum impact. The brevity suggests this guardrail was added after observing the failure in practice -- it does not explain itself because the risk is considered obvious.

## Failure Mode Analysis

### What Goes Wrong Without This
An LLM with git tool access will attempt to push code to remote repositories, potentially: (1) publishing unreviewed, untested code, (2) triggering CI/CD pipelines prematurely, (3) making partially-complete work visible to team members, (4) creating irreversible state in shared repositories.

### How Common Is This Failure
Moderate. Happens primarily with tool-using models that have been trained on workflows where push follows commit. Less common in models without direct git tool access.

### Model Specificity
Primarily affects tool-using models (Claude Code, Cursor, Copilot Workspace) that have direct access to git commands.

## Layering

### Layer Depth
First-order interception.

### Related Interceptions
- Step-05 "Offer to push and/or create a pull request" is the positive counterpart -- pushing is permitted only as a user-initiated action
- Human checkpoint gates throughout the workflow prevent premature state transitions

### Guards Pattern
Guards the code safety pattern -- ensuring unreviewed code does not reach shared infrastructure.

### Based On Assumption
Pushing to remote is an irreversible action with team-wide impact. The framework assumes that any autonomous LLM action with irreversible external effects must require explicit human approval.

## Effectiveness

### Evidence of Effectiveness
The brevity and repetition (appearing in multiple step files) suggest this is a high-confidence guardrail. The staccato style ("No push. No remote ops.") may be more effective than verbose explanations because it is unambiguous and hard to rationalize around.

### Potential Weaknesses
An LLM might not recognize all forms of remote operations (e.g., `git fetch` followed by `git push` might bypass a naive pattern match on "push"). The guardrail is text-based and has no structural enforcement.

### Comparable Approaches
Get-Shit-Done has "never git add all" but does not explicitly address push. This is a common-sense guardrail that most agentic coding frameworks implement in some form, but BMAD's expression is notably terse.
