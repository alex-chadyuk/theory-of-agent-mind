# Pattern: Autonomy Mode Spectrum

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: automation-boundaries
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-auto-mode.md
- **Lines**: 6-16
- **Quote**:
> Auto mode is active. The user chose continuous, autonomous execution. You should:
> 1. **Execute immediately** — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
> 2. **Minimize interruptions** — Prefer making reasonable assumptions over asking questions for routine decisions.
> 3. **Prefer action over planning** — Do not enter plan mode unless the user explicitly asks. When in doubt, start coding.
> 4. **Expect course corrections** — The user may provide suggestions or course corrections at any point; treat those as normal input.
> 5. **Do not take overly destructive actions** — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation.
> 6. **Avoid data exfiltration** — Post even routine messages to chat platforms or work tickets only if the user has directed you to.

### Additional Occurrences

**Minimal mode strips all ambient features** (system-prompt-minimal-mode.md, line 6):
> Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1... Explicitly provide context via: --system-prompt[-file], --append-system-prompt[-file], --add-dir (CLAUDE.md dirs), --mcp-config, --settings, --agents, --plugin-dir.

**Plan mode: front-loaded checkpoint** (framework report):
> Plan Mode (Mode | EnterPlanMode tool call): Locks agent to read-only + plan-file-only writes. 5-phase workflow: understand, explore (parallel), design (parallel), review, present.

**Worker mode: constrained delegation** (framework report):
> Instructions for workers in a /batch or parallel workflow. After implementing: invoke simplify skill, run unit tests, test end-to-end per coordinator's recipe, commit and push, create PR with `gh pr create`, report with `PR: <url>` as final line. Workers do not spawn further sub-agents.

**Default mode: configurable ceiling, hard floor** (framework report):
> The result is a layered prescriptiveness: a hard floor of safety constraints... combined with a configurable ceiling of autonomy (auto mode, minimal mode, worktree isolation for batch work).

**Security monitor as autonomy overlay** (framework report):
> For autonomous operation contexts, a security monitor agent evaluates each action against block/allow rules before execution — acting as a runtime policy enforcement layer independent of the main agent.

## Pattern Description

Claude Code implements a multi-dimensional autonomy spectrum across four named modes plus the security monitor overlay. Each mode adjusts a different axis of the autonomy-oversight tradeoff:

**Default mode** (no special activation):
- Confirmation required for irreversible/shared-state actions
- CLAUDE.md auto-discovery active (ambient context loading)
- Hooks active (automatic side effects)
- Plan mode available on demand
- Human in the loop for significant decisions

**Auto mode** (user activates):
- Execute immediately on "reasonable assumptions"
- Minimize interruptions for routine decisions
- Prefer action over planning
- Safety floor preserved: destructive actions, production modifications, data exfiltration still require confirmation
- Course corrections welcomed — user can steer without breaking the mode

**Plan mode** (EnterPlanMode tool call or user request):
- Locks to read-only + plan-file-only writes
- Upfront investment: parallel exploration + parallel plan agents before any action
- Human checkpoint at plan approval before any execution begins
- ExitPlanMode is the only valid approval mechanism
- Overrides all other instructions: "This supercedes any other instructions you have received"

**Minimal mode** (programmatic/scripted use):
- Strips all ambient features: hooks, LSP, plugin sync, auto-memory, background prefetches, keychain reads, CLAUDE.md auto-discovery
- Context must be provided explicitly via CLI flags
- Authentication strictly via API key (no OAuth, no keychain)
- Designed for non-interactive programmatic pipelines where ambient features would interfere

**Worker mode** (spawned by /batch coordinator):
- Fixed execution protocol: simplify → test → e2e → commit → PR → report PR URL
- Cannot spawn further sub-agents (no delegation)
- Each worker isolated in a git worktree
- Reports structured result; coordinator does not poll

The modes define a spectrum from maximum human oversight (plan mode front-loads the checkpoint) to minimum human oversight (auto mode for low-risk work, minimal mode for scripted pipelines). The security monitor is an orthogonal overlay available for autonomous operation contexts.

## Underlying Theory

The framework's implicit claim: **the optimal autonomy level is not fixed — it depends on (1) the user's risk tolerance and (2) the task's blast radius. Modes are the mechanism for users to declare their risk tolerance; checkpoint placement within modes is the mechanism for the agent to assess blast radius**.

Plan mode is an interesting economic case: it invests upfront in expensive parallel exploration and planning before any execution, because the cost of re-doing execution after a wrong plan is higher than the upfront planning cost. This is "measure twice, cut once" formalized as a mode.

Auto mode is the inverse: it trades the cost of interruptions (which has a real productivity cost in continuous execution contexts) for a slightly higher risk of needing a course correction. The explicit "expect course corrections" instruction acknowledges this as the intended dynamic — it is not a failure mode, it is the mode's operating model.

Minimal mode reveals a different economic problem: ambient features (hooks, auto-memory, CLAUDE.md loading) are valuable in interactive sessions but become interference in programmatic pipelines. The mode is not about reducing autonomy — it is about reducing context noise that would confuse a scripted pipeline.

Worker mode reveals a third constraint: in a parallelized execution context, workers that could spawn sub-agents would create coordination explosions. The "cannot spawn further sub-agents" rule is an economic constraint on coordination complexity, not a safety constraint.

## Mechanism

### Structure
**User activates mode** → **mode-specific instruction overlay loads** → **checkpoint thresholds shift** → **ambient features enabled/disabled accordingly**

Mode selection is unconditional: modes cannot partially apply each other (auto mode doesn't inherit plan mode behavior, etc.), except that safety floors persist across all modes.

**Safety floor (all modes)**:
- Destructive operations → confirmation required
- Data exfiltration → blocked
- Force push to main → blocked even if requested
- Pre-commit hook bypass → blocked except on explicit user request

### Enforcement
- Mode prompts are loaded as system prompt fragments (same authority as safety rules)
- Plan mode: "supercedes any other instructions you have received" — highest override weight
- Minimal mode: explicit list of features to disable — not configurable per-feature
- Worker mode: "Workers do not spawn further sub-agents" — constraint embedded in agent design
- Auto mode safety floor: explicitly stated as exception carve-out, not general override

### Variations
- **Remote Plan Mode / Ultraplan**: variant of plan mode for cloud/remote sessions with diagram-rich output
- **Learning mode**: inverts autonomy for educational purposes — actively waits for human code contributions
- **Buddy mode**: not an autonomy mode — a gamified engagement overlay
- **Security monitor overlay**: available in autonomous contexts, adds a policy enforcement layer on top of any mode

## Cross-References

### Relies On Assumptions
- "Reasonable assumptions" is a well-defined category that agents can reliably identify (auto mode)
- Plan approval is a meaningful gate — users will actually review before approving
- "Independent implementable in isolated git worktrees" is assessable (worker mode)
- Ambient features (hooks, auto-memory) are distinguishable from features needed by scripted pipelines (minimal mode)

### Protected By Interceptions
- Safety floor is non-negotiable across all modes — modes adjust the ceiling, not the floor
- Security monitor is an independent evaluation layer, not defeatable by mode selection
- Auto mode course correction expectation prevents the mode from being used as an "ignore all feedback" mode

### Composes With Patterns
- Reversibility-based checkpoint placement (auto mode adjusts reversible-action thresholds; checkpoints for irreversible actions persist)
- Parallelization ROI model (plan mode uses parallel exploration; /batch uses worker mode with worktree isolation)
- Model tiering (modes interact with model selection — plan mode's parallel agents use full model)

### Instances Across Frameworks
- **BMAD**: Quick Flow / Full Lifecycle / One-Shot define ceremony levels, not autonomy levels — closer to effort allocation than autonomy adjustment
- Claude Code is distinctive in having named operational modes that adjust confirmation thresholds and ambient feature loading independently of task ceremony

## Economic Attributes
- **Cost Tier**: variable by mode — Plan mode is highest (parallel agents upfront); Auto mode is lowest (minimum interruption overhead); Minimal mode is lowest infrastructure cost (no ambient features); Worker mode is constrained-execution cost
- **When to Skip**: Modes are user-selected, not algorithmic. The framework never auto-activates plan mode or auto mode without explicit user intent (auto mode: "the user chose continuous, autonomous execution"). The default mode is the baseline; all others require explicit activation.
- **Tradeoff**: Auto mode gains execution throughput, sacrifices fine-grained oversight; Plan mode gains plan quality and human approval, sacrifices upfront time; Minimal mode gains scripting cleanliness, sacrifices ambient intelligence; Worker mode gains parallelization scale, sacrifices coordination flexibility. Each mode names its tradeoff explicitly in its design.
