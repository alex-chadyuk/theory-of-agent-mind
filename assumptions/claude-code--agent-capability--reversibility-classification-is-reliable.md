# Assumption: Agents Can Reliably Classify Action Reversibility

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8
- **Quote**:
> Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding.

### Supporting Evidence
- **File**: system-prompts/system-prompt-executing-actions-with-care.md, Lines 12-14
> Examples of the kind of risky actions that warrant user confirmation:
> - Destructive operations: deleting files/branches, dropping database tables, killing processes, rm -rf, overwriting uncommitted changes
> - Hard-to-reverse operations: force-pushing (can also overwrite upstream), git reset --hard, amending published commits, removing or downgrading packages/dependencies, modifying CI/CD pipelines

- **File**: system-prompts/system-prompt-auto-mode.md, Lines 14
> Do not take overly destructive actions — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation.

## The Assumption

Claude Code's core safety model rests on the assumption that an agent can reliably classify any given action as either "local and reversible" (proceed freely) or "hard to reverse / shared-state" (pause and confirm). This classification is the gating mechanism for the entire confirmation-before-action system. The framework provides example categories but leaves the classification judgment to the agent. The assumption is that an LLM can make this judgment accurately and consistently across the enormous variety of operations it might encounter.

## Why This Is an Assumption

The alternative is that reversibility classification is itself unreliable — that an agent might misclassify a destructive operation as safe, or might be deceived by a benign-looking command that has catastrophic side effects. A framework that doubted this capability would either enumerate every permitted action explicitly (a whitelist) or require human approval for all actions (too slow). Claude Code sits between these poles, betting that the agent's reversibility judgment is good enough to gate confirmations correctly. Whether LLMs can reliably distinguish "git commit" (reversible) from "git push --force" (hard to reverse) in all contexts is an empirical question the framework does not resolve.

## Implications

The entire "check with the user before proceeding" architecture depends on this assumption holding. If the agent misclassifies a destructive action as reversible, no safety mechanism catches it — the Security Monitor runs afterward, not before every tool call. The framework's provision of examples rather than a closed enumeration signals that the designers believe the agent can generalize from examples to new situations, which is itself an additional sub-assumption.

## Dependencies and Conflicts

### Depends On
- Agent has sufficient understanding of the operating environment to know when state is "shared"
- Agent can predict downstream effects of actions before executing them

### Conflicts With
- Security Monitor's explicit skepticism about agent judgment on scope escalation
- The BMAD framework, which tends toward exhaustive enumeration rather than agent judgment

### Related Patterns
- "Measure twice, cut once" principle embedded in executing-actions-with-care
- Examples-based instruction pattern (not exhaustive whitelist)

### Related Interceptions
- Security Monitor block rules provide a backstop for cases where reversibility classification fails
- Git safety protocol enumerates hard NEVER-rules for the highest-risk git operations

### Theory Linkage
- Reflects a theory of agent capability as generalizing from examples, not just pattern-matching to lists
- Linked to the "blast radius" theory of harm — assumes agents can reason about downstream effects
