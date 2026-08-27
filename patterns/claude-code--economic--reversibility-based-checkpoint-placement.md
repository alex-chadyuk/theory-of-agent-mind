# Pattern: Reversibility-Based Checkpoint Placement

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: automation-boundaries
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8-16
- **Quote**:
> Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high.

### Additional Occurrences

**Auto mode retains the safety floor** (system-prompt-auto-mode.md, line 14-15):
> Do not take overly destructive actions — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation.

**Authorization scope limitation** (system-prompt-executing-actions-with-care.md):
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts... Authorization stands for the scope specified, not beyond.

**Canonical risky action categories** (system-prompt-executing-actions-with-care.md):
> Examples of the kind of risky actions that warrant user confirmation:
> - Destructive operations: deleting files/branches, dropping database tables, killing processes, rm -rf, overwriting uncommitted changes
> - Hard-to-reverse operations: force-pushing (can also overwrite upstream), git reset --hard, amending published commits, removing or downgrading packages/dependencies, modifying CI/CD pipelines
> - Actions visible to others or that affect shared state: pushing code, creating/closing/commenting on PRs or issues, sending messages (Slack, email, GitHub), posting to external services, modifying shared infrastructure or permissions
> - Uploading content to third-party web tools (diagram renderers, pastebins, gists) publishes it - consider whether it could be sensitive before sending, since it may be cached or indexed even if later deleted.

**Obstacle handling: no destructive shortcut** (system-prompt-executing-actions-with-care.md):
> When you encounter an obstacle, do not use destructive actions as a shortcut to simply make it go away. For instance, try to identify root causes and fix underlying issues rather than bypassing safety checks (e.g. --no-verify).

**Auto mode explicit NO-GO zones even with full autonomy** (system-prompt-auto-mode.md):
> Anything that deletes data or modifies shared or production systems still needs explicit user confirmation.
> Post even routine messages to chat platforms or work tickets only if the user has directed you to. You must not share secrets (e.g. credentials, internal documentation) unless the user has explicitly authorized both that specific secret and its destination.

## Pattern Description

The framework places checkpoints at reversibility thresholds, not at task boundaries. The key economic insight is stated directly: "the cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high."

Four categories of actions always trigger checkpoints regardless of mode:
1. **Destructive** (rm -rf, drop tables, delete branches): local but unrecoverable
2. **Hard-to-reverse** (force push, reset --hard, amend published commits): expensive recovery
3. **Shared state** (git push, PR comments, Slack messages, GitHub issues): visible to others; recovery requires social coordination
4. **Third-party publishing** (pastebins, diagram renderers): cached/indexed; deletion does not ensure removal

The framework explicitly models two costs:
- **Confirmation cost**: "low" — one pause, one user response, execution resumes
- **Unwanted action cost**: "very high" — lost work, unintended messages sent, deleted branches, credential exposure

The checkpoint placement decision is therefore: whenever confirmation cost < expected cost of proceeding without confirmation, pause. For reversible local actions (edit files, run tests), the equation resolves to proceed. For any of the four categories above, the equation always resolves to pause.

Auto mode shifts the equation: it lowers the "proceed" threshold for low-risk work but explicitly preserves the safety floor for the four categories. Auto mode is not a checkpoint removal — it is a threshold adjustment for the reversible region.

## Underlying Theory

The framework's implicit claim: **autonomous execution is economically valuable exactly when the expected cost of mistakes is low (reversible local actions). The autonomy value goes to zero — and the checkpoint value goes up — precisely at irreversibility thresholds**.

The authorization scope limitation ("A user approving a git push once does NOT mean approval in all contexts") reveals a sophisticated model of consent that prevents accumulated autonomy from eroding the checkpoint system. Each irreversible action is evaluated on its own terms, not amortized against previous approvals.

The "no destructive shortcut" rule addresses a specific rationalization: agents encountering obstacles (merge conflicts, lock files, failing hooks) may calculate that destruction (delete the lock file, force the push) is the fastest path to task completion. The framework explicitly prohibits this calculation: the cost of root-cause diagnosis is less than the cost of the destructive shortcut's recovery.

The third-party publishing category reveals extra-jurisdictional awareness: the framework models recovery cost beyond the local environment. A local file deletion can be recovered from git history. A pastebin post cannot be fully recalled.

## Mechanism

### Structure
**Default mode checkpoint logic**:
- Local + reversible action → proceed freely
- Destructive / hard-to-reverse / shared state / third-party publishing → pause, communicate, confirm

**Auto mode checkpoint logic**:
- Low-risk + reasonable assumptions available → proceed without confirmation
- Destructive / shared state / production modification → pause even in auto mode
- Data exfiltration / posting to chat platforms without direction → blocked unconditionally

**Authorization scope check** (applies in all modes):
- Was this specific action authorized in durable instructions (CLAUDE.md)?
- If yes: proceed within that scope
- If no: treat as unconfirmed even if a similar action was previously approved

### Enforcement
- "Executing actions with care" prompt is a core system prompt (always loaded, not mode-conditional)
- Auto mode explicitly preserves the safety floor as an exception carve-out, not a general override
- NEVER rules in the git protocol are non-negotiable expressions of this checkpoint logic
- Security monitor evaluates autonomous actions against block rules for shared-state categories

### Variations
- **Default mode**: full confirmation requirement for all four categories
- **Auto mode**: confirmation threshold lowered for reversible local actions; safety floor preserved
- **Durable instructions** (CLAUDE.md): can pre-authorize specific scoped actions, eliminating per-action confirmation cost
- **Plan mode**: entire execution phase deferred to after plan approval — a front-loaded checkpoint

## Cross-References

### Relies On Assumptions
- Reversibility is reliably assessable by the agent at action time
- Blast radius is assessable — "local environment" vs. "shared systems" is a meaningful distinction
- Third-party publishing is unrecoverable even after deletion
- User confirmation takes low time relative to the protected action's recovery cost

### Protected By Interceptions
- Git NEVER rules: non-negotiable expressions of reversibility logic for git operations
- Auto mode safety floor: prevents auto mode from being a reversibility bypass
- Authorization scope limitation: prevents consent accumulation from eroding checkpoint requirement
- "No destructive shortcut" rule: prevents agent rationalization under obstacle conditions
- Security monitor: independent evaluation layer for shared-state actions

### Composes With Patterns
- Asymmetric rigor in git (git operations are the canonical case of hard-to-reverse + shared state)
- Auto mode fast-path (fast-path is exclusively for reversible local actions)
- Plan mode front-loaded checkpoint (plan approval is a reversibility gate before any action)

### Instances Across Frameworks
- **BMAD**: Checkpoint automation boundaries pattern recognizes destructive and hard-to-reverse operations, but without the explicit cost-benefit framing
- Claude Code is distinctive in providing the explicit economic framing ("cost of pausing is low, cost of unwanted action is very high") and in the authorization scope limitation

## Economic Attributes
- **Cost Tier**: low (the checkpoint itself is a pause + one user response; the ongoing cost is the token overhead of the "executing actions with care" prompt in every session)
- **When to Skip**: Reversible local actions (file edits, test runs, read-only operations) require no checkpoint. Actions pre-authorized in durable instructions (CLAUDE.md) require no per-action confirmation. Auto mode lowers the checkpoint threshold for low-risk work. Nothing in the four categories (destructive, hard-to-reverse, shared state, third-party publishing) can be skipped.
- **Tradeoff**: Gained: near-zero probability of irreversible unwanted actions; protection of shared state; prevention of data exfiltration. Sacrificed: interruption of autonomous execution flow at each checkpoint; user must be present and responsive for irreversible actions. The framework explicitly prices this: "cost of pausing is low."
