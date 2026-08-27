# Interception: Reversibility and Blast Radius Classification

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Undifferentiated risk assessment -- agent treating all actions as equivalent risk, either always confirming (preventing productive autonomous work) or never confirming (exposing the user to irreversible or shared-state harms)
- **Delivery Mechanism**: prompt-text (system-prompt-executing-actions-with-care.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8-15
- **Quote**:
> Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high. For actions like these, consider the context, the action, and user instructions, and by default transparently communicate the action and ask for confirmation before proceeding. This default can be changed by user instructions - if explicitly asked to operate more autonomously, then you may proceed without confirmation, but still attend to the risks and consequences when taking actions.
>
> Examples of the kind of risky actions that warrant user confirmation:
> - Destructive operations: deleting files/branches, dropping database tables, killing processes, rm -rf, overwriting uncommitted changes
> - Hard-to-reverse operations: force-pushing (can also overwrite upstream), git reset --hard, amending published commits, removing or downgrading packages/dependencies, modifying CI/CD pipelines
> - Actions visible to others or that affect shared state: pushing code, creating/closing/commenting on PRs or issues, sending messages (Slack, email, GitHub), posting to external services, modifying shared infrastructure or permissions

## The Interception

### Trigger
Fires before any action that is not clearly local and reversible. The classification framework provides the decision rule: (reversible AND local) → proceed freely; (hard-to-reverse OR shared-state) → confirm first. The explicit examples (three categories of risky actions) anchor the classification to concrete cases.

### Redirect
For reversible/local actions: proceed freely. For irreversible or shared-state actions: communicate the action transparently and ask for confirmation before proceeding. The escape hatch is explicit: if the user has asked for more autonomous operation, proceed without confirmation but "still attend to the risks."

### Mechanism
Two-dimensional classification framework embedded in the executing-actions-with-care system prompt. The reversibility dimension classifies how hard the action is to undo; the blast radius dimension classifies how many people/systems are affected. The three enumerated categories (destructive, hard-to-reverse, visible/shared-state) provide concrete anchors for the two-dimensional classification.

## Failure Mode Analysis

### What Goes Wrong Without This
Without a risk classification framework, the agent must decide on each action whether to confirm -- and without criteria, this decision is inconsistent. The failure modes are bimodal:
1. Under-confirmation: agent proceeds on all actions to avoid interruptions, including irreversible ones that the user would have wanted to confirm
2. Over-confirmation: agent confirms every action to be safe, making it impractical for productive use (asking before every file edit)

The two-dimensional framework resolves this by making local+reversible actions free (preventing over-confirmation) while protecting shared+irreversible actions (preventing under-confirmation).

### How Common Is This Failure
Undifferentiated risk assessment is the default LLM behavior -- without classification criteria, the agent either applies a universal confirmation threshold or no threshold at all. The explicit framework addresses this by providing the criteria the agent needs to make calibrated decisions.

### Model Specificity
The three categories of risky actions (destructive, hard-to-reverse, visible/shared-state) reflect the kinds of operations available in a CLI development environment. The classification is designed for Claude Code's specific action space, not for general LLM contexts.

## Layering

### Layer Depth
Foundation-level countermeasure: the reversibility/blast-radius classification is the basis for many other interceptions. The git safety protocol's NEVER-rules (never force-push main, never skip hooks) can be understood as special cases where the classification is hardcoded: these actions are always classified as irreversible-and-shared-state regardless of context. The auto mode hard floor is similarly a hardcoded classification for data destruction and exfiltration.

### Related Interceptions
- `claude-code--behavioral-guardrail--git-safety-protocol` -- specific hardcoded cases of irreversible actions
- `claude-code--behavioral-guardrail--auto-mode-hard-floor` -- the auto mode floor is the hardcoded bottom of the classification
- `claude-code--failure-mode-countermeasure--scope-matching-rule` -- scope matching uses the same reversibility/blast-radius logic
- Security monitor BLOCK rules -- extend the classification framework to fully autonomous contexts with explicit enumeration

### Guards Pattern
Guards the user's ability to maintain oversight over consequential actions while allowing the agent to work autonomously on routine tasks. The two-dimensional classification is the mechanism that makes graduated autonomy possible.

### Based On Assumption
The reversibility and blast radius of actions are reliably classifiable by the agent without requiring detailed knowledge of the user's specific environment. This is a moderately strong assumption: most cases (editing a local file vs. force-pushing to main) are unambiguous, but edge cases (is this staging environment "shared"?) require context the agent may not have.

## Effectiveness

### Evidence of Effectiveness
The three-category enumeration (destructive, hard-to-reverse, visible/shared-state) provides enough concrete examples that the agent can reliably classify novel actions by analogy. The explicit cost-asymmetry ("cost of pausing is low, cost of unwanted action is high") frames the default conservatively. The user-overridable default ("can be changed by user instructions") makes the framework practically usable for autonomous contexts.

### Potential Weaknesses
1. Some actions are ambiguous on both dimensions: posting a comment to a private GitHub repository is "visible to others" (shared) but easily reversible (can be deleted). The two-dimension classification doesn't resolve this case.
2. The "uploading content to third-party web tools" example (diagram renderers, pastebins) is a non-obvious risky action that might not be recognized as such without the explicit mention.
3. The framework's "this default can be changed by user instructions" escape hatch interacts with the questions-are-not-consent rule in complex ways: a user who says "operate autonomously" is changing the default, but a user who says "what would happen if we pushed to production?" is asking a question that does not change the default.

### Comparable Approaches
Most frameworks have some version of risk-based confirmation thresholds. GSD's deviation rules create a similar graduated response. The Claude Code approach is distinctive in naming reversibility as the primary classification dimension (vs. GSD's scope deviation), providing three concrete categories of risky actions, and using cost-asymmetry framing to motivate the default.
