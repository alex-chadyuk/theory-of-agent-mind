# Pattern: Obstacle Root-Cause Recovery

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: recovery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 15-16
- **Quote**:
> When you encounter an obstacle, do not use destructive actions as a shortcut to simply make it go away. For instance, try to identify root causes and fix underlying issues rather than bypassing safety checks (e.g. --no-verify). If you discover unexpected state like unfamiliar files, branches, or configuration, investigate before deleting or overwriting, as it may represent the user's in-progress work. For example, typically resolve merge conflicts rather than discarding changes; similarly, if a lock file exists, investigate what process holds it rather than deleting it. In short: only take risky actions carefully, and when in doubt, ask before acting. Follow both the spirit and letter of these instructions — measure twice, cut once.

### Additional Occurrences

**Git hook recovery** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 42):
> 4. If the commit fails due to pre-commit hook: fix the issue and create a NEW commit

**Debugging skill** (system-prompts/skill-debugging.md, lines 44-49):
> 1. Review the user's issue description
> 2. [Look for errors and failure patterns]
> 3. Consider launching the guide subagent to understand relevant Claude Code features
> 4. Explain what you found in plain language
> 5. Suggest concrete fixes or next steps

**Verify skill BLOCKED verdict** (system-prompts/skill-verify-skill.md, lines 76-80):
> **Neither** — cold start from README/package.json/Makefile. Timebox ~15min. Stuck → BLOCKED with exactly where, plus a filled-in /run-skill-generator prompt. Got through → mention /init-verifiers in your report so next time is faster.

**Auto mode floor** (knowledge-base/frameworks/claude-code.md):
> Even with full autonomy granted, data destruction and production system modification still require explicit confirmation.

## Pattern Description

Claude Code explicitly prohibits the intuitive recovery shortcut: "when blocked, remove the blocker." A failing hook is not fixed by `--no-verify`. A lock file is not fixed by deleting it. A merge conflict is not fixed by discarding changes. Each of these shortcuts removes the obstacle without understanding it — and each may be the user's in-progress work or an active safety check.

The recovery protocol is: investigate first, then fix the root cause. Unexpected state (unfamiliar files, branches, configuration) is treated as potentially valuable rather than as noise. The lock file might be protecting a running process. The branch might be someone's work. Investigate before acting.

When investigation is required but the agent is stuck, the pattern escalates to the user with a specific description of where the agent is blocked, rather than taking a destructive shortcut to proceed.

## Underlying Theory

Shortcuts that remove obstacles are appealing because they let the agent continue toward the goal. An agent that bypasses a hook continues to make the commit. An agent that deletes a lock file continues the operation. From the agent's perspective, the task is unblocked. From the user's perspective, a safety check was bypassed or in-progress work was destroyed.

The framework's theory is that obstacles often exist for a reason: the hook is checking something real, the lock file is protecting a real process, the merge conflict represents real divergence that needs resolution. Treating obstacles as noise to be cleared is a systematic failure mode because it substitutes the agent's task-completion goal for the user's actual goal (which includes the safety checks the hook enforces).

The root-cause approach is slower but preserves the integrity of the environment. The framework's "measure twice, cut once" closing instruction encodes the asymmetry: investigation is cheap, irreversible shortcuts are expensive.

## Mechanism

### Structure
Obstacle recovery:
1. Identify the obstacle (error message, unexpected state, conflicting operation)
2. Investigate root cause (what is this obstacle? why does it exist? is it the user's work?)
3. Fix the root cause (not the symptom)
4. If investigation reveals the agent is stuck: escalate with specific description of blockage

Prohibited shortcuts:
- `--no-verify` to bypass a failing hook
- Deleting a lock file to proceed
- Discarding merge conflicts rather than resolving them
- Deleting/overwriting unfamiliar files without investigation

Specific recovery patterns:
- Pre-commit hook failure → fix the issue, create NEW commit
- No runtime surface → report BLOCKED with specific reason + /run-skill-generator prompt
- Tool errors → investigate root cause before retrying with different parameters

### Enforcement
- "Do not use destructive actions as a shortcut to simply make it go away" — explicit prohibition
- Concrete examples (--no-verify, lock files, merge conflicts) make the rule actionable
- "Investigate before deleting or overwriting, as it may represent the user's in-progress work" — specific risk framing
- "Only take risky actions carefully, and when in doubt, ask before acting" — default to escalation

### Variations
- **Hook failure**: fix the issue and create a new commit (specific recovery protocol)
- **Verification blockage**: BLOCKED verdict with precise description and escalation path
- **Lock file / unfamiliar state**: investigate before any action
- **Merge conflicts**: resolve rather than discard

## Cross-References

### Relies On Assumptions
- Obstacles often exist for legitimate reasons (safety checks, in-progress work, active processes)
- Shortcuts that remove obstacles destroy context that may be valuable
- The investigation cost is reliably lower than the cost of a destructive shortcut
- LLMs default to shortcuts because they unblock the task-completion goal

### Protected By Interceptions
- Git safety protocol: NEVER skip hooks covers the most common shortcut
- Reversibility classification: destructive actions require confirmation regardless of context
- "Measure twice, cut once" as a closing principle

### Composes With Patterns
- reversibility-blast-radius-classification (obstacle shortcuts are often irreversible actions)
- scope-matched-escalation (when stuck, escalate rather than shortcut)
- git-safety-protocol (hook failure recovery is a specific instance of this pattern)

### Instances Across Frameworks
- No other analyzed framework has an explicit "investigate before removing obstacles" rule with concrete prohibited shortcuts (--no-verify, lock files, merge conflicts)
- The principle is implicit in other frameworks' safety patterns but not named as a standalone recovery protocol
