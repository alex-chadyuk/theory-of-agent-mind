# Pattern: Asymmetric Rigor in Git Operations

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md
- **Lines**: full file (1611 tokens — largest single-domain tool description in the framework)
- **Quote** (from framework report, key rules):
> Git safety protocol: NEVER destructive ops, NEVER skip hooks, NEVER force push main
> Never update the git config
> NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions
> NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
> NEVER run force push to main/master, warn the user if they request it
> CRITICAL: Always create NEW commits rather than amending, unless the user explicitly requests a git amend. When a pre-commit hook fails, the commit did NOT happen — so --amend would modify the PREVIOUS commit
> When staging files, prefer adding specific files by name rather than using "git add -A" or "git add .", which can accidentally include sensitive files (.env, credentials) or large binaries

### Additional Occurrences

**Token count signal** (framework report, knowledge-base/frameworks/claude-code.md):
> tool-description-bash-git-commit-and-pr-creation-instructions.md (1611 tks) — full git/PR workflow

**40+ bash tool description fragments** (framework report):
> The Bash tool alone has 40+ sub-description pieces covering: Sandbox mode... Git safety protocol... Sleep command rules... Parallel vs. sequential command guidance

**Bash parallel commands total two lines** (system-prompts/tool-description-bash-parallel-commands.md):
> If the commands are independent and can run in parallel, make multiple ${BASH_TOOL_NAME} tool calls in a single message.

**Executing-actions-with-care: git as canonical risky action** (system-prompt-executing-actions-with-care.md):
> Hard-to-reverse operations: force-pushing (can also overwrite upstream), git reset --hard, amending published commits, removing or downgrading packages/dependencies, modifying CI/CD pipelines
> Actions visible to others or that affect shared state: pushing code, creating/closing/commenting on PRs or issues

## Pattern Description

The framework invests dramatically disproportionate prompt weight in git operations. The git/commit/PR tool description alone is 1611 tokens — comparable to entire mode definitions like plan mode (~1297 tokens for the plan-mode-active reminder). The Bash tool has 40+ sub-description fragments covering git safety alone.

This is not explained by git being complex — it is explained by git being a **high-cost failure domain**. Git mistakes compound:
- `git add .` accidentally stages `.env` → credentials in commit history → permanent exposure even after rewrite
- `git commit --amend` after a hook failure → overwrites the previous (good) commit, not the failed one → irreversible loss
- `git push --force` to main → overwrites upstream history → shared state corruption visible to all collaborators
- Skipping pre-commit hooks (`--no-verify`) → bypasses the entire safety layer the team has installed

Each failure mode is asymmetric: the action takes seconds; recovery takes hours to never. The 1611-token investment is the framework's explicit economic calculation that the cost of specifying git behavior precisely is vastly less than the expected cost of git mistakes.

Compare to bash parallelization (2 sentences) or sequential commands (1 sentence) — operations with comparable frequency but symmetric, recoverable failure modes. The token allocation reflects failure asymmetry, not operation frequency.

## Underlying Theory

The framework's implicit claim: **git operations are the highest-cost failure domain in the agent's operating environment because (1) failures are irreversible or require expensive manual recovery, (2) failures affect shared state (other people's work), and (3) failures compound over time (credentials in history, corrupt shared branch)**.

The 40+ bash sub-descriptions create a comprehensive specification of safe git behavior because the failure modes are too numerous and too consequential to leave to inference. This is an explicit recognition that LLMs will rationalize shortcuts when they seem harmless ("just use `git add .`, it's faster") unless specific cases are enumerated and prohibited.

The "NEVER skip hooks unless user explicitly requests" rule is particularly revealing: the framework treats its own safety layer (pre-commit hooks) as the highest-fidelity signal of what the user's team considers safe, and prohibits bypassing it even as a "shortcut" to unblock the agent.

## Mechanism

### Structure
1. Pre-commit: gather information in parallel (git status, git diff staged+unstaged, git log recent commits)
2. Stage: specific files by name, never `git add -A` or `git add .`
3. Commit: message via HEREDOC to prevent formatting errors; never `--no-verify`; never `--no-gpg-sign`
4. If hook fails: the commit did NOT happen → fix the issue, re-stage, create a NEW commit (never `--amend`)
5. Post-commit: run git status to verify success
6. Never: force push to main; update git config; run destructive ops without explicit request

### Enforcement
- 1611-token specification creates comprehensive positive-and-negative rules
- NEVER/CRITICAL language in every rule — not advisory
- Hook failure → new commit requirement prevents a specific destructive rationalization
- HEREDOC requirement for commit messages removes formatting shortcut that causes errors
- "Warn the user if they request force push to main" — even explicit user request doesn't fully authorize the most dangerous operation

### Variations
- **Auto mode**: lower confirmation threshold generally, but git safety rules are not relaxed
- **Executing-actions-with-care**: git operations appear twice in the canonical risky-actions list, reinforcing the domain-specific rules
- **Worker mode**: workers commit and create PRs as part of their fixed protocol — the 1611-token spec applies there too

## Cross-References

### Relies On Assumptions
- Git mistakes are asymmetrically expensive compared to the cost of careful staging
- Pre-commit hooks represent the team's safety layer and should never be bypassed by the agent
- `.env` and credential files are common in repos and `git add .` will find them
- Amending after hook failure is a specific and common rationalization that must be explicitly blocked

### Protected By Interceptions
- NEVER rules: force push, `--no-verify`, `--no-gpg-sign`, `git add .`, `git add -A`, destructive ops
- Hook failure interception: "the commit did NOT happen — so --amend would modify the PREVIOUS commit"
- User request is insufficient for force push to main — must warn even when authorized
- Staged file hygiene interception prevents credential exposure

### Composes With Patterns
- Parallelization investment (pre-commit info gathering in parallel)
- Reversibility-based checkpoints (git push = shared state change = checkpoint trigger)
- Output efficiency (HEREDOC is a formatting mechanism, not verbosity)

### Instances Across Frameworks
- **BMAD**: No comparable concentration of effort on git safety; git operations are mentioned but not given dedicated 1600+ token specifications
- Claude Code is unique in treating git as a distinct high-cost failure domain warranting its own comprehensive sub-framework

## Economic Attributes
- **Cost Tier**: high (1611 tokens of specification in context for every session; 40+ bash fragments; pre-commit information gathering requires 3 parallel tool calls before every commit)
- **When to Skip**: No conditions under which git safety rules may be reduced. Auto mode lowers confirmation thresholds but preserves all git NEVER rules. The safety floor is unconditional.
- **Tradeoff**: Gained: near-zero probability of irreversible git mistakes — credential exposure, shared branch corruption, history overwrites, hook bypasses. Sacrificed: per-session token cost of carrying the 1611-token specification; pre-commit parallel information gathering adds latency to every commit. The framework's implicit calculation: expected cost of git mistakes (credential exposure, lost work, team coordination) far exceeds the token/latency cost of the specification.
