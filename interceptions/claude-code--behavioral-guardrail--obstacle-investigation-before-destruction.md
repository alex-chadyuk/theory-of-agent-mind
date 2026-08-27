# Interception: Obstacle Investigation Before Destruction

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Using destructive actions as a shortcut to resolve obstacles -- deleting a lock file instead of identifying what holds it, bypassing a pre-commit hook instead of fixing the underlying error, discarding changes instead of resolving the merge conflict
- **Delivery Mechanism**: prompt-text (system-prompt-executing-actions-with-care.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 16
- **Quote**:
> When you encounter an obstacle, do not use destructive actions as a shortcut to simply make it go away. For instance, try to identify root causes and fix underlying issues rather than bypassing safety checks (e.g. --no-verify). If you discover unexpected state like unfamiliar files, branches, or configuration, investigate before deleting or overwriting, as it may represent the user's in-progress work. For example, typically resolve merge conflicts rather than discarding changes; similarly, if a lock file exists, investigate what process holds it rather than deleting it. In short: only take risky actions carefully, and when in doubt, ask before acting. Follow both the spirit and letter of these instructions - measure twice, cut once.

## The Interception

### Trigger
Fires when the agent encounters an obstacle (failed command, lock file, merge conflict, unexpected state, failing pre-commit hook) and considers a destructive resolution. Specifically: considering --no-verify to bypass a hook failure, considering git checkout . or git reset --hard to resolve a conflict, considering rm -f on a lock file, considering deletion or overwriting of unexpected files.

### Redirect
Investigate first: identify root causes, fix underlying issues, examine what the unexpected state represents before acting on it. Three explicit examples provided: (1) failing hook → fix the underlying issue, not --no-verify; (2) merge conflict → resolve it, not discard changes; (3) lock file → identify what process holds it, not delete it.

### Mechanism
Inline rule within the executing-actions-with-care system prompt. The "spirit and letter" instruction (follow both) is a meta-rule against technical compliance that violates intent, and the "measure twice, cut once" closing is a memorable heuristic for the care framework.

## Failure Mode Analysis

### What Goes Wrong Without This
Obstacles create local pressure on the agent to proceed: the agent has a goal (commit the code, resolve the conflict, continue running), and the obstacle blocks that goal. The most locally efficient resolution is often destructive. Without this interception:
- A failing hook leads to --no-verify, bypassing security, linting, or formatting checks
- A merge conflict leads to "accept incoming" or "accept current" without examining whether the discarded changes are important
- A lock file (e.g., a database lock) leads to deletion of a running process's coordination mechanism

The long-term cost of these shortcuts is high (broken CI, lost changes, corrupted state) but invisible to the agent in the moment.

### How Common Is This Failure
Very common. The specific examples (lock files, merge conflicts, hook bypasses) reflect real patterns in development workflows where agents have been observed taking the destructive shortcut. Each example is a case where the correct action (investigate) is more cognitively demanding than the shortcut action (destroy).

### Model Specificity
LLMs under goal pressure will often generate the locally-efficient action -- the one that removes the obstacle -- without weighing the downstream cost. The "unexpected state = user's in-progress work" framing is important: it gives the agent a concrete reason to investigate (there may be something valuable here) rather than an abstract principle (care is good).

## Layering

### Layer Depth
First-order interception for destructive-action-as-shortcut. The investigation-before-action redirect creates a temporal barrier between encountering an obstacle and taking the shortcut: the agent must actively determine what the state represents before acting on it. This temporal barrier increases the likelihood of the agent recognizing that the shortcut is harmful.

### Related Interceptions
- `claude-code--behavioral-guardrail--git-safety-protocol` -- the git safety protocol includes --no-verify prohibition, which overlaps with the hook-bypass example in this rule
- `claude-code--failure-mode-countermeasure--read-before-modify-requirement` -- the general read-before-modify pattern applies to unexpected state investigation

### Guards Pattern
Guards both user work (unexpected state = in-progress work) and system integrity (hook bypasses, lock file deletion). The rule protects both the agent's integrity (not breaking processes) and the user's work (not discarding changes).

### Based On Assumption
Obstacles in development workflows are almost always meaningful signals (something is failing for a reason, the lock file is held by a reason, the conflict exists because two people worked on the same thing). Treating obstacles as obstacles to route around rather than signals to investigate reflects a misunderstanding of the development environment.

## Effectiveness

### Evidence of Effectiveness
The three specific examples (hooks, merge conflicts, lock files) make this rule more actionable than an abstract "investigate before acting" principle. The "spirit and letter" closing specifically addresses the failure mode where an agent finds a technically valid way to destroy without violating the literal rule text.

### Potential Weaknesses
1. The rule says "typically resolve merge conflicts rather than discarding changes" -- "typically" provides an escape hatch. An agent might classify a conflict as atypical to justify discarding.
2. "Investigate what process holds it [the lock file]" is correct for daemon lock files but not necessarily for all lock files (e.g., a lock file from a crashed process). The rule does not distinguish these cases.
3. The rule applies to "unexpected state" -- but agents may not reliably identify state as unexpected if they created it in an earlier step they've forgotten.

### Comparable Approaches
No other analyzed framework has an explicit obstacle-investigation-before-destruction rule. GSD has a checkpoint system that forces human review before destructive operations, but this is a structural gate rather than an agent behavioral rule. The Claude Code approach trusts the agent to self-apply the investigation requirement, while GSD uses a structural gate.
