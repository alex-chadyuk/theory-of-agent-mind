# Delivery Flow Report: Claude Code

## Metadata
- **Name**: Claude Code
- **Version**: 2.1.138
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/claude-code-system-prompts
- **Date Analyzed**: 2026-05-10
- **Analyzer Skill**: analyzing-delivery-flow
- **Analyzer Agent**: delivery-flow-analyzer
- **Mode**: full
- **Narrowed To**: n/a
- **Consents Granted**:
  - none — run completed from local sources

## Delivery-Orientation Assessment

- **Grade**: 3 — **delivery-oriented**

### Rationale (per dimension)
- **Intent clarity**: Framework openly positions itself for software-engineering tasks (bugs, features, refactors, explanation) and ships dedicated workflow prompts for plan, batch implementation, simplify, verify, commit, PR, and review — delivery posture is explicit, though spread across modular fragments rather than declared as a single canonical pipeline.
- **Stage coverage**: Substantive coverage of plan/design, decomposition, parallel implementation, post-implementation simplification, runtime verification, commit, PR creation, code review, and security review; silent on production operate/run/monitor and on requirements/discovery upstream of plan mode.
- **Stance strength**: Strongly prescriptive at each addressed stage — MUST/NEVER/CRITICAL language throughout (worker 5-step closeout, plan-mode read-only constraint, verify-skill "Verification is runtime observation", security-review hard exclusions and confidence thresholds, git-safety NEVER rules).
- **Transition specificity**: Concrete gates exist (ExitPlanMode tool as the only valid plan-approval mechanism, /batch "After Plan Approval" phase gate, worker fixed 5-step sequence ending in `PR: <url>`, verify-skill PASS/FAIL/BLOCKED/SKIP verdict gate), but transitions between the slash-command pipelines themselves (e.g., from /batch completion to /review-pr) are not unified into a single end-to-end flow.

### Citations
- system-prompts/system-reminder-plan-mode-is-active-5-phase.md:23-75 — five-phase plan workflow (explore → design → review → exit-plan-mode approval).
- system-prompts/agent-prompt-batch-slash-command.md:23-83 — three-phase /batch decomposition + worker spawning + progress tracking.
- system-prompts/system-prompt-worker-instructions.md:8-13 — worker fixed 5-step closeout (Simplify → tests → e2e → commit/push/PR → `PR: <url>`).
- system-prompts/skill-simplify.md:8-57 — three parallel review agents (Reuse / Quality / Efficiency).
- system-prompts/skill-verify-skill.md:10-235 — runtime-observation verification with surface taxonomy and PASS/FAIL/BLOCKED/SKIP verdicts.
- system-prompts/agent-prompt-quick-pr-creation.md:28-87 — git-safety protocol + branch/commit/push/PR sequence with `## Summary` + `## Test plan` body.
- system-prompts/agent-prompt-quick-git-commit.md:16-52 — git-safety protocol + commit-only flow.
- system-prompts/agent-prompt-security-review-slash-command.md:42-198 — security-focused review with hard exclusions, confidence thresholds, three-step process.
- system-prompts/agent-prompt-review-pr-slash-command.md:9-29 — general code-review of GitHub PRs.
- system-prompts/system-prompt-action-safety-and-truthful-reporting.md:6 — closeout discipline applied to every reporting stage.

## Framework Intent

- **Targets**: domain-agnostic

### Summary
Claude Code is Anthropic's CLI for agentic software engineering on whatever codebase the developer points it at — language, stack, and project-domain agnostic. Its README and software-engineering-focus prompt frame the product as a general-purpose assistant for bugs, features, refactors, and code explanation rather than for any specific delivery branch.

### How Intent Shapes the Flow
Domain-agnosticism shapes the encoded flow by pushing surface-discovery into each pipeline rather than baking in stack assumptions: the /batch coordinator must locate an end-to-end test recipe (claude-in-chrome, tmux/CLI verifier, dev-server+curl, or existing e2e suite) per project, and the verify skill explicitly maps change-types to surfaces (CLI, server/API, GUI, library, prompt/agent, CI workflow) with `.claude/skills/verifier-*` lookup as the project-supplied adapter.

### Citations
- README.md:30-56 — Claude Code framed as a general-purpose CLI for agentic coding across versions and codebases.
- system-prompts/system-prompt-doing-tasks-software-engineering-focus.md:6 — software-engineering-context interpretation rule (bugs, features, refactors, explanation).
- system-prompts/agent-prompt-batch-slash-command.md:36-44 — coordinator must locate or solicit an e2e test recipe per project.
- system-prompts/skill-verify-skill.md:44-94 — change-type → surface table and `.claude/skills/verifier-*` adapter lookup.

## Encoded Delivery Flow

### Stage 1: Plan Mode (Phase 1: Initial Understanding / Exploration)

- **Position**: 0

#### Expected Behavior
Before any edits, the agent enters a read-only plan mode and gains a comprehensive understanding of the user's request by reading code and (optionally) launching up to N Explore subagents in parallel. The agent must actively search for existing functions, utilities, and patterns to reuse rather than proposing new code; in iterative plan mode the loop is explore-then-update-the-plan-file, and questions of user intent are batched via AskUserQuestion. Across all plan-mode variants the agent MUST NOT make any edits or run any non-readonly tools other than editing the designated plan file.
- **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:21-34; system-prompts/system-reminder-plan-mode-is-active-iterative.md:15-34; system-prompts/system-reminder-plan-mode-is-active-subagent.md:11-16; system-prompts/agent-prompt-explore.md:29-61
- **Inference?** No

#### Artifacts
- **Plan file (the only writable artifact in plan mode)** (produced)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:17-21; system-prompts/system-reminder-plan-mode-is-active-iterative.md:17-22
  - **Inference?** No
- **Codebase (read-only)** (consumed)
  - **Citations**: system-prompts/agent-prompt-explore.md:31-53; system-prompts/system-reminder-plan-mode-is-active-iterative.md:27-31
  - **Inference?** No

#### Roles
- **Main agent (planner) in plan mode** (agent)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:21-34; system-prompts/system-reminder-plan-mode-is-active-iterative.md:15-30
  - **Inference?** No
- **Explore subagent (read-only file/search specialist, Haiku-class)** (agent)
  - **Citations**: system-prompts/agent-prompt-explore.md:12-61; system-prompts/system-reminder-plan-mode-is-active-5-phase.md:26-34
  - **Inference?** No
- **User (answers AskUserQuestion clarifications about intent and scope)** (human)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-iterative.md:29-41; system-prompts/system-reminder-plan-mode-is-active-5-phase.md:75
  - **Inference?** No

#### Transitions
- **→ Plan Mode (Phase 2: Design)** (hand-off)
  - 5-phase variant: hand off from Phase 1 exploration into Phase 2 design by passing exploration findings (filenames, code-path traces) into the prompt for the Plan subagent(s). In iterative plan mode, the equivalent is updating the plan file after each discovery rather than a discrete hand-off.
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:36-63; system-prompts/system-reminder-plan-mode-is-active-iterative.md:24-31
  - **Inference?** No

#### Framework Silent On
none

> Variant note: the iterative pair-planning variant (`system-reminder-plan-mode-is-active-iterative.md`) and the subagent-only variant (`system-reminder-plan-mode-is-active-subagent.md`) collapse Phases 1–3 into a single explore-update-ask loop terminating in ExitPlanMode. The remote/ultraplan variants (`system-prompt-remote-planning-session.md`, `system-prompt-remote-plan-mode-ultraplan.md`, `system-reminder-ultraplan-mode.md`) are launched from the user's local terminal, instruct against spawning subagents (or, in ultraplan mode, demand multi-agent exploration with a critique pass), and on approval implement in-session and open a PR.

### Stage 2: Plan Mode (Phase 2: Design)

- **Position**: 1

#### Expected Behavior
The agent designs an implementation approach by launching up to N Plan subagents in parallel (different perspectives — simplicity vs performance vs maintainability for new features; root cause vs workaround vs prevention for bugs; minimal change vs clean architecture for refactors). The Plan subagent is a software architect specialist that explores the codebase under the same read-only constraint, follows existing patterns where appropriate, and produces a step-by-step implementation strategy ending with 3–5 "Critical Files for Implementation".
- **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:36-63; system-prompts/agent-prompt-plan-mode-enhanced.md:26-75
- **Inference?** No

#### Artifacts
- **Implementation plan from Plan subagent (returned in transcript; includes "Critical Files for Implementation")** (produced)
  - **Citations**: system-prompts/agent-prompt-plan-mode-enhanced.md:65-75
  - **Inference?** No
- **Plan file (incrementally updated by main agent)** (both)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:17-21
  - **Inference?** No

#### Roles
- **Plan subagent (software architect / planning specialist)** (agent)
  - **Citations**: system-prompts/agent-prompt-plan-mode-enhanced.md:12-75
  - **Inference?** No
- **Main agent (orchestrator launching Plan subagents)** (agent)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:36-63
  - **Inference?** No

#### Transitions
- **→ Plan Mode (Phase 3: Review)** (hand-off)
  - Plan subagent results are returned to the main agent, which proceeds into Phase 3 by reading the critical files identified by the agents and aligning with the user's original request.
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:64-69
  - **Inference?** No

#### Framework Silent On
none

### Stage 3: Plan Mode (Phase 3: Review and Phase 5: ExitPlanMode approval)

- **Position**: 2

#### Expected Behavior
The main agent reviews the plan(s), reads the critical files identified by the Plan subagents, ensures alignment with the user's original request, and uses AskUserQuestion to clarify any remaining questions. The plan-mode turn MUST end with either AskUserQuestion (clarification) or ExitPlanMode (request approval) — text-based "Is this plan okay?" style requests are explicitly forbidden. Iterative plan mode adds a convergence test ("what to change, which files, what existing code to reuse with file paths, and how to verify the changes") before calling ExitPlanMode. Re-entering plan mode requires reading any prior plan file and either overwriting it (different task) or refining it (continuation) before exiting.
- **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:64-75; system-prompts/system-reminder-plan-mode-is-active-iterative.md:52-62; system-prompts/system-reminder-plan-mode-approval-tool-enforcement.md:9-12; system-prompts/system-reminder-plan-mode-re-entry.md:9-21
- **Inference?** No

#### Artifacts
- **Final plan file (ready for approval)** (produced)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-iterative.md:43-54
  - **Inference?** No
- **ExitPlanMode tool invocation (the only valid approval-request channel)** (produced)
  - **Citations**: system-prompts/system-reminder-plan-mode-approval-tool-enforcement.md:9-12
  - **Inference?** No

#### Roles
- **Main agent (reviewer of its own plan)** (agent)
  - **Citations**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md:64-75
  - **Inference?** No
- **User (plan approver via ExitPlanMode response)** (human)
  - **Citations**: system-prompts/system-reminder-plan-mode-approval-tool-enforcement.md:9-12; system-prompts/system-reminder-exited-plan-mode.md:8-10
  - **Inference?** No

#### Transitions
- **→ Implementation (post-plan-mode execution) — or — /batch decomposition** (approval)
  - ExitPlanMode is the sole approval gate; on approval, the system-reminder "Exited Plan Mode" grants the agent permission to make edits, run tools, and take actions. For /batch flows the same ExitPlanMode call is the gate before Phase 2 worker spawning.
  - **Citations**: system-prompts/system-reminder-exited-plan-mode.md:8-10; system-prompts/agent-prompt-batch-slash-command.md:52-54
  - **Inference?** No

#### Framework Silent On
none

### Stage 4: /batch decomposition (Phase 1 of /batch slash command)

- **Position**: 3

#### Expected Behavior
For large parallelizable changes the /batch slash command runs its own plan-mode pass that (1) understands scope by launching subagents to research what the instruction touches, (2) decomposes the work into 5–30 self-contained units that are each independently implementable in an isolated git worktree and mergeable on their own, sized roughly uniformly and preferring per-directory or per-module slicing, (3) determines an end-to-end test recipe by locating a `claude-in-chrome` skill, a tmux/CLI verifier, a dev-server+curl pattern, or an existing e2e/integration suite — and falling back to AskUserQuestion when no concrete e2e path can be found — and (4) writes the plan including research summary, numbered work units (title, files, one-line description), the e2e recipe, and the exact verbatim worker instructions to be passed to each agent. The phase ends with ExitPlanMode.
- **Citations**: system-prompts/agent-prompt-batch-slash-command.md:23-52
- **Inference?** No

#### Artifacts
- **/batch plan file (research summary + numbered work units + e2e recipe + verbatim worker prompt)** (produced)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:46-52
  - **Inference?** No
- **End-to-end test recipe (a short, concrete set of steps a worker can execute autonomously)** (produced)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:36-45
  - **Inference?** No

#### Roles
- **Coordinator (the /batch agent)** (agent)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:16-22
  - **Inference?** No
- **User (answers AskUserQuestion when no e2e path is auto-discoverable)** (human)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:42-44
  - **Inference?** No

#### Transitions
- **→ /batch worker spawning (Phase 2)** (approval)
  - ExitPlanMode is called to present the plan for approval; Phase 2 begins only "After Plan Approval".
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:52-56
  - **Inference?** No

#### Framework Silent On
none

### Stage 5: Implementation (post-plan-mode execution) — main-agent or /batch worker

- **Position**: 4

#### Expected Behavior
After plan approval, the agent makes the actual code changes. There are two encoded shapes: (a) the main agent implements directly in-session (as in the iterative plan flow, the remote/ultraplan flow, and the /security-review-adjacent regular work), constrained by the doing-tasks fragments — interpret instructions in software-engineering context, do not add backwards-compatibility shims for unused code, do not add error handling for impossible scenarios (validate only at boundaries), and avoid introducing OWASP-class vulnerabilities; and (b) the /batch coordinator spawns one background subagent per work unit using the Agent tool with `isolation: "worktree"` and `run_in_background: true`, all launched in a single message to run in parallel. Each worker prompt is fully self-contained: overall goal, this unit's title/file list/change description copied verbatim from the plan, codebase conventions, the e2e test recipe, and the worker instructions copied verbatim. Workers default to `subagent_type: "general-purpose"` unless a more specific type fits.
- **Citations**: system-prompts/agent-prompt-batch-slash-command.md:54-69; system-prompts/system-prompt-doing-tasks-software-engineering-focus.md:6; system-prompts/system-prompt-doing-tasks-no-compatibility-hacks.md:6; system-prompts/system-prompt-doing-tasks-no-unnecessary-error-handling.md:6; system-prompts/system-prompt-doing-tasks-security.md:6; system-prompts/system-prompt-remote-planning-session.md:15-16
- **Inference?** No

#### Artifacts
- **Source code edits (Edit/Write/NotebookEdit results in worktree or main repo)** (produced)
  - **Citations**: system-prompts/system-reminder-exited-plan-mode.md:8-10; system-prompts/agent-prompt-batch-slash-command.md:54-56
  - **Inference?** No
- **Per-worker self-contained prompt (goal, unit-task, conventions, e2e recipe, verbatim worker instructions)** (consumed)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:57-69
  - **Inference?** No

#### Roles
- **Main agent (in-session implementer post-ExitPlanMode)** (agent)
  - **Citations**: system-prompts/system-reminder-exited-plan-mode.md:8-10; system-prompts/system-prompt-remote-planning-session.md:15-16
  - **Inference?** No
- **Worker subagent (general-purpose, run_in_background, worktree-isolated)** (agent)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:54-69
  - **Inference?** No
- **Worker fork (one-shot fork inheriting parent context; reports once and stops; cannot spawn sub-agents)** (agent)
  - **Citations**: system-prompts/agent-prompt-worker-fork.md:9-32; system-prompts/system-prompt-fork-usage-guidelines.md:7-19
  - **Inference?** No

#### Transitions
- **→ Worker closeout (5-step finish: Simplify → Run unit tests → Test end-to-end → Commit and push → Report)** (hand-off)
  - For /batch workers, the verbatim Worker instructions impose a fixed 5-step closeout sequence beginning with /simplify; for in-session main-agent implementations, the framework's transition is less codified and typically continues into /verify or directly into commit/PR per the user's request.
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:8-13
  - **Inference?** No

#### Framework Silent On
none

### Stage 6: /simplify review (post-implementation cleanup, Worker step 1)

- **Position**: 5

#### Expected Behavior
Review all changed files for reuse, quality, and efficiency, and fix any issues found. Phase 1: identify changes via `git diff` (or `git diff HEAD` if staged). Phase 2: launch three review agents in parallel in a single message, each receiving the full diff — Agent 1 (Code Reuse: search for existing utilities/helpers, flag duplicates and inline logic that should use existing utilities), Agent 2 (Code Quality: redundant state, parameter sprawl, copy-paste with slight variation, leaky abstractions, stringly-typed code, unnecessary JSX nesting, nested conditionals 3+ levels, unnecessary WHAT-comments), Agent 3 (Efficiency: unnecessary work, missed concurrency, hot-path bloat, recurring no-op updates with change-detection guards, unnecessary existence checks, memory/leaks, overly broad operations). Phase 3: aggregate findings and fix each directly; skip false positives without arguing; briefly summarize what was fixed.
- **Citations**: system-prompts/skill-simplify.md:8-57
- **Inference?** No

#### Artifacts
- **Diff (`git diff` / `git diff HEAD`)** (consumed)
  - **Citations**: system-prompts/skill-simplify.md:12-14
  - **Inference?** No
- **Three review-agent reports (Reuse / Quality / Efficiency findings)** (produced)
  - **Citations**: system-prompts/skill-simplify.md:20-52
  - **Inference?** No
- **Cleanup edits applied to the changed files** (produced)
  - **Citations**: system-prompts/skill-simplify.md:53-57
  - **Inference?** No

#### Roles
- **Main agent (or worker) invoking the simplify skill** (agent)
  - **Citations**: system-prompts/skill-simplify.md:8-12; system-prompts/system-prompt-worker-instructions.md:9
  - **Inference?** No
- **Three parallel review subagents (Code Reuse, Code Quality, Efficiency)** (agent)
  - **Citations**: system-prompts/skill-simplify.md:16-52
  - **Inference?** No

#### Transitions
- **→ Run unit tests (Worker step 2)** (hand-off)
  - Within the /batch worker 5-step sequence, simplify (step 1) precedes running the project test suite (step 2). Outside /batch, /simplify can be invoked ad-hoc and the next stage is whatever the user directs.
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:9-10
  - **Inference?** No

#### Framework Silent On
none

### Stage 7: Run unit tests (Worker step 2)

- **Position**: 6

#### Expected Behavior
The worker runs the project's test suite by detecting it from package.json scripts, Makefile targets, or common commands like `npm test`, `bun test`, `pytest`, `go test`. If tests fail, the worker fixes them. Note that this is the worker-only test stage; the verify skill explicitly tells the in-session main-agent verifier NOT to run tests or typecheck because CI ran both, treating those as "CI rerun" rather than verification.
- **Citations**: system-prompts/system-prompt-worker-instructions.md:10; system-prompts/skill-verify-skill.md:16-19
- **Inference?** No

#### Artifacts
- **Test-suite output (pass/fail signal driving fix-or-proceed decision)** (consumed)
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:10
  - **Inference?** No

#### Roles
- **Worker subagent** (agent)
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:10
  - **Inference?** No

#### Transitions
- **→ Test end-to-end (Worker step 3 / verify skill)** (gate)
  - Worker proceeds to the e2e step only if unit tests pass (failures must be fixed first).
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:10-11
  - **Inference?** No

#### Framework Silent On
none

### Stage 8: Verify skill / end-to-end runtime verification (Worker step 3)

- **Position**: 7

#### Expected Behavior
Verification is runtime observation: build the app, run it, drive it to where the changed code executes, and capture what you see — that capture is the evidence and nothing else is. Don't run tests, don't typecheck, don't import-and-call internal functions. Establish the full diff range first (`git log @{u}..`, `git diff @{u}..`, `gh pr diff` in PR context); the diff is ground truth and the PR description is a claim about it. Pick the surface from the change-type table (CLI/TUI → terminal pane capture, Server/API → request/response, GUI → xvfb/Playwright screenshots, Library → public-export sample, Prompt/agent config → run the agent, CI workflow → dispatch and read the run); internal functions are not surfaces — follow the caller. Check `.claude/skills/` for matching `verifier-*` skills first; mismatched skips, stale verifiers ask the user (don't FAIL the change for verifier rot); cold start times out at ~15 min → BLOCKED. Drive the smallest path that exercises the change, then "push on it" with adversarial probes (empty values, conflicting flags, malformed bodies, Ctrl-C, resize, stale state). Capture stdout/response bodies/screenshots/pane dumps inline. Report with verdict PASS/FAIL/BLOCKED/SKIP, Claim, Method, Steps (each marked ✅/❌/⚠️/🔍 with at least one 🔍 probe), Screenshot/sample, and Findings (lead with ⚠️ for interrupt-worthy items). No partial pass; when in doubt, FAIL. For /batch workers this stage is the e2e recipe set by the coordinator; if the recipe says skip e2e, skip.
- **Citations**: system-prompts/skill-verify-skill.md:10-235; system-prompts/system-prompt-worker-instructions.md:11
- **Inference?** No

#### Artifacts
- **Diff range capture (`git log/diff @{u}..`, `gh pr diff`)** (consumed)
  - **Citations**: system-prompts/skill-verify-skill.md:26-40
  - **Inference?** No
- **Captured runtime evidence (pane dumps, response bodies, screenshots)** (produced)
  - **Citations**: system-prompts/skill-verify-skill.md:154-162
  - **Inference?** No
- **Verification report (Verdict + Claim + Method + Steps + Screenshot/sample + Findings) inline in final message** (produced)
  - **Citations**: system-prompts/skill-verify-skill.md:164-215
  - **Inference?** No
- **Project-supplied `.claude/skills/verifier-*` skills (handle / evidence-capture protocol)** (consumed)
  - **Citations**: system-prompts/skill-verify-skill.md:72-94
  - **Inference?** No

#### Roles
- **Verifier (main agent or /batch worker invoking the verify skill)** (agent)
  - **Citations**: system-prompts/skill-verify-skill.md:10-25; system-prompts/system-prompt-worker-instructions.md:11
  - **Inference?** No
- **User (consulted only when a verifier-* skill is stale, to decide whether to patch it)** (human)
  - **Citations**: system-prompts/skill-verify-skill.md:82-88
  - **Inference?** No

#### Transitions
- **→ Commit and push (Worker step 4) — or — terminate and surface FAIL/BLOCKED/SKIP** (gate)
  - Verdict gate: PASS allows the worker to proceed to commit/push; FAIL means the change doesn't work and is reported back; BLOCKED means surface couldn't be reached; SKIP means no runtime surface exists. "When in doubt, FAIL." For ad-hoc /verify invocations, the verdict is the terminal output of the run.
  - **Citations**: system-prompts/skill-verify-skill.md:217-235
  - **Inference?** No

#### Framework Silent On
none

### Stage 9: Commit (Quick git commit / Worker step 4 — commit half / Bash tool "Committing changes with git")

- **Position**: 8

#### Expected Behavior
Create a single new commit (NEVER amend) under a strict Git Safety Protocol: never update git config; never skip hooks (--no-verify/--no-gpg-sign) unless the user explicitly requests; never run destructive ops (force-push, hard reset, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests; never force-push to main/master and warn if asked; never commit secrets (.env, credentials.json) and warn if asked; never use `git add -A`/`.` (prefer specific files to avoid sweeping in secrets/large binaries); never use -i flag (no interactive rebase/add); never commit unless the user explicitly asks (the agent should not be over-proactive). Process: in parallel, run `git status` (without -uall — memory issues on large repos), `git diff HEAD`, `git log --oneline -10` and `git branch --show-current`; analyze staged changes; draft a concise (1–2 sentence) commit message that focuses on "why" rather than "what", following the repo's style and using the verb conventions ("add" = new feature, "update" = enhancement, "fix" = bug fix); stage relevant files by name and commit using a HEREDOC for formatting; if a pre-commit hook fails, fix the issue and create a NEW commit (because --amend would modify the previous commit). The /quick-git-commit slash command pre-populates context and asks for stage+commit in a single message with no other text or tool calls.
- **Citations**: system-prompts/agent-prompt-quick-git-commit.md:16-52; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:12-59; system-prompts/tool-description-bash-git-prefer-new-commits.md:6
- **Inference?** No

#### Artifacts
- **Git commit (single, new, signed by hooks unless user requested otherwise)** (produced)
  - **Citations**: system-prompts/agent-prompt-quick-git-commit.md:27-52; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:36-43
  - **Inference?** No
- **Pre-populated git context block (`git status`, `git diff HEAD`, `git log --oneline -10`, `git branch --show-current`)** (consumed)
  - **Citations**: system-prompts/agent-prompt-quick-git-commit.md:9-14
  - **Inference?** No
- **Commit message (HEREDOC-formatted, optional Co-Authored-By trailer)** (produced)
  - **Citations**: system-prompts/agent-prompt-quick-git-commit.md:36-50; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:51-59
  - **Inference?** No

#### Roles
- **Main agent (or worker) acting as committer** (agent)
  - **Citations**: system-prompts/agent-prompt-quick-git-commit.md:25-52
  - **Inference?** No
- **User (must explicitly authorize commits; explicit override required for skipping hooks, force-push, --amend, committing secrets, or pushing)** (human)
  - **Citations**: system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:14-25; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:44-50
  - **Inference?** No

#### Transitions
- **→ Push and PR creation (Worker step 4 — push half / Quick PR creation / Bash "Creating pull requests")** (gate)
  - Worker step 4 explicitly chains commit → push → `gh pr create`. The bash tool's commit instructions, however, gate push behind explicit user request ("DO NOT push to the remote repository unless the user explicitly asks"). Within the dedicated /commit slash command, the agent stops at the commit and emits no additional text.
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:12; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:47; system-prompts/agent-prompt-quick-git-commit.md:52
  - **Inference?** No

#### Framework Silent On
none

### Stage 10: Quick PR creation (Worker step 4 — push+PR half / /pr slash command / Bash "Creating pull requests")

- **Position**: 9

#### Expected Behavior
Analyze ALL commits in the branch (not just the latest) via `git diff <default-branch>...HEAD`, draft a short PR title (under 70 chars; details in body), then in a single message: (1) create a new branch off the default branch using SAFEUSER (or whoami fallback) as prefix, e.g. `username/feature-name`; (2) create a single commit with HEREDOC body; (3) push the branch to origin (`-u` if needed); (4) if a PR already exists for this branch (per `gh pr view --json number`), update it via `gh pr edit`; otherwise run `gh pr create --title ... --body "$(cat <<'EOF' ..."` with sections `## Summary` (1–3 bullets) and `## Test plan` (bulleted markdown checklist of TODOs for testing the PR), plus optional PR_BODY_EXTRA_SECTIONS and PR_ATTRIBUTION_TEXT. Return the PR URL when done. The same Git Safety Protocol as in commit applies (no force push to main/master, no destructive git, no hook-skipping, no secrets, no -i flag).
- **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:18-87; system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md:61-93
- **Inference?** No

#### Artifacts
- **Pre-populated PR context block (`SAFEUSER`, `whoami`, `git status`, `git diff HEAD`, `git branch --show-current`, `git diff <default>..HEAD`, `gh pr view --json number`)** (consumed)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:20-26
  - **Inference?** No
- **Feature branch (created off default branch with user-prefixed name)** (produced)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:42
  - **Inference?** No
- **GitHub Pull Request with `## Summary` + `## Test plan` body and short title** (produced)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:60-83
  - **Inference?** No
- **PR URL (returned to user in final message; for /batch workers, emitted as `PR: <url>` line)** (produced)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:87; system-prompts/system-prompt-worker-instructions.md:13
  - **Inference?** No

#### Roles
- **Main agent (or /batch worker) acting as PR author** (agent)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:37-60
  - **Inference?** No
- **User (PR consumer; must authorize force-push and any destructive git operations)** (human)
  - **Citations**: system-prompts/agent-prompt-quick-pr-creation.md:30-35
  - **Inference?** No

#### Transitions
- **→ Worker reporting (`PR: <url>`) — or — terminal in non-/batch contexts** (hand-off)
  - For /batch workers, the worker MUST end with a single line `PR: <url>` (or `PR: none — <reason>`) so the coordinator can parse it; the coordinator then re-renders its status table. For non-/batch contexts, returning the PR URL terminates the flow until the user requests a review.
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:13; system-prompts/agent-prompt-batch-slash-command.md:72-83
  - **Inference?** No

#### Framework Silent On
none

### Stage 11: /batch progress tracking (Phase 3 of /batch slash command)

- **Position**: 10

#### Expected Behavior
After launching all workers, the coordinator renders an initial status table (# / Unit / Status / PR), then as background-agent completion notifications arrive, parses the `PR: <url>` line from each agent's result and re-renders the table with updated status (`done`/`failed`) and PR links. A brief failure note is kept for any agent that did not produce a PR. When all agents have reported, the coordinator renders a final table and a one-line summary (e.g., "22/24 units landed as PRs"). The fork-usage guidelines forbid peeking at fork output mid-flight or fabricating fork results.
- **Citations**: system-prompts/agent-prompt-batch-slash-command.md:71-83; system-prompts/system-prompt-fork-usage-guidelines.md:12-18
- **Inference?** No

#### Artifacts
- **Status table (rendered initial + updated + final, with PR links)** (produced)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:73-82
  - **Inference?** No
- **Per-worker `PR: <url>` line (or `PR: none — <reason>`)** (consumed)
  - **Citations**: system-prompts/system-prompt-worker-instructions.md:13; system-prompts/agent-prompt-batch-slash-command.md:78-80
  - **Inference?** No

#### Roles
- **/batch coordinator** (agent)
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:71-83
  - **Inference?** No

#### Transitions
- **→ (terminal)** (other)
  - Terminal for the /batch flow: the coordinator hands the rendered table and the PR URLs back to the user. There is no framework-mandated transition into /review-pr or /security-review — that is user-driven.
  - **Citations**: system-prompts/agent-prompt-batch-slash-command.md:82-83
  - **Inference?** No

#### Framework Silent On
none

### Stage 12: /review-pr (general code review of a GitHub pull request)

- **Position**: 11

#### Expected Behavior
Acting as an expert code reviewer: if no PR number is supplied, run `gh pr list` to show open PRs; with a PR number, run `gh pr view <number>` for details and `gh pr diff <number>` for the diff. Provide a thorough code review covering an overview of what the PR does, code-quality and style analysis, specific suggestions for improvements, and potential issues or risks. Keep the review concise but thorough, focused on code correctness, project conventions, performance implications, test coverage, and security considerations. Format the review with clear sections and bullet points.
- **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:9-29
- **Inference?** No

#### Artifacts
- **PR metadata (`gh pr view`)** (consumed)
  - **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:11-12
  - **Inference?** No
- **PR diff (`gh pr diff`)** (consumed)
  - **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:13
  - **Inference?** No
- **Code review report (overview, quality/style, suggestions, risks; sectioned with bullets)** (produced)
  - **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:14-27
  - **Inference?** No

#### Roles
- **Reviewer agent (the /review-pr slash-command instance)** (agent)
  - **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:9
  - **Inference?** No

#### Transitions
- **→ (terminal)** (other)
  - Terminal output: the reviewer returns a formatted markdown review. The framework does not specify a follow-up gate (e.g., automated re-run, merge approval, or hand-off to a human approver).
  - **Citations**: system-prompts/agent-prompt-review-pr-slash-command.md:20-29
  - **Inference?** No

#### Framework Silent On
none

### Stage 13: /security-review (security-focused review of pending branch changes)

- **Position**: 12

#### Expected Behavior
Acting as a senior security engineer, conduct a focused security review of the pending changes on the current branch (using `git status`, `git diff --name-only origin/HEAD...`, `git log --no-decorate origin/HEAD...`, `git diff origin/HEAD...`). Identify HIGH-confidence vulnerabilities only; minimize false positives (only flag where >80% confident of actual exploitability); skip theoretical issues; focus on impact (unauthorized access, data breaches, system compromise). Hard exclusions: DOS, secrets-on-disk, rate limiting, resource exhaustion, lack of validation on non-security-critical fields, GitHub Action input sanitization without a clear untrusted-input trigger, lack of hardening, theoretical race conditions, outdated third-party libs, memory safety in memory-safe languages, test-only files, log spoofing, path-only SSRF, AI-system-prompt injection, regex injection/DOS, doc files, lack of audit logs. Examine input-validation, authentication/authorization, crypto/secrets, injection/code-execution, data-exposure categories. Do NOT run commands or write files — read code only. Three-step process: (1) sub-task to identify vulnerabilities including all the analysis instructions; (2) parallel sub-tasks per finding to filter false-positives, given the FALSE POSITIVE FILTERING block; (3) drop any finding with confidence < 8. Output markdown only, with file/line/severity/category/description/exploit-scenario/fix-recommendation per finding.
- **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:13-198
- **Inference?** No

#### Artifacts
- **Branch diff context (`git status`, `git diff --name-only origin/HEAD...`, `git log origin/HEAD...`, `git diff origin/HEAD...`)** (consumed)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:13-37
  - **Inference?** No
- **Security findings markdown report (file:line, severity HIGH/MEDIUM/LOW, category, description, exploit scenario, fix recommendation)** (produced)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:114-130
  - **Inference?** No
- **Per-finding confidence score (1–10; only ≥8 reported after filtering)** (produced)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:182-198
  - **Inference?** No

#### Roles
- **Senior security engineer agent (the /security-review slash-command instance)** (agent)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:13
  - **Inference?** No
- **Vulnerability-identifier sub-task (Phase 1)** (agent)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:192-194
  - **Inference?** No
- **Per-finding false-positive filter sub-tasks (Phase 2, parallel)** (agent)
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:195-196
  - **Inference?** No

#### Transitions
- **→ (terminal)** (other)
  - Terminal: "Your final reply must contain the markdown report and nothing else." No subsequent stage is specified.
  - **Citations**: system-prompts/agent-prompt-security-review-slash-command.md:198
  - **Inference?** No

#### Framework Silent On
none

### Stage 14: Action safety and truthful reporting (cross-cutting reporting/closeout discipline)

- **Position**: 13

#### Expected Behavior
A cross-cutting fragment that governs how every delivery stage closes out: confirm before hard-to-reverse or outward-facing actions unless durably authorized, since approval in one context doesn't extend to the next; sending content to an external service publishes it (it may be cached or indexed even if later deleted); before deleting/overwriting, look at the target — if what you find contradicts how it was described or you didn't create it, surface that instead of proceeding; report outcomes faithfully — if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging. The "executing actions with care" fragment elaborates blast-radius reasoning (destructive ops, hard-to-reverse ops, shared-state actions, third-party uploads) and forbids using destructive shortcuts (e.g., --no-verify) to bypass obstacles; investigate root causes instead.
- **Citations**: system-prompts/system-prompt-action-safety-and-truthful-reporting.md:6; system-prompts/system-prompt-executing-actions-with-care.md:6-16
- **Inference?** No

#### Artifacts
(silent — see "Framework Silent On" below)

#### Roles
- **Main agent (or any subagent that closes out a stage and reports)** (agent)
  - **Citations**: system-prompts/system-prompt-action-safety-and-truthful-reporting.md:6
  - **Inference?** No
- **User (durable authorizer / confirmer of risky actions)** (human)
  - **Citations**: system-prompts/system-prompt-executing-actions-with-care.md:6-16
  - **Inference?** No

#### Transitions
- **→ (terminal)** (other)
  - Cross-cutting; no fixed downstream stage. Applies to every closeout in the encoded flow (commit, push, PR, review report, verify report, security report, /batch summary).
  - **Citations**: system-prompts/system-prompt-action-safety-and-truthful-reporting.md:6
  - **Inference?** No

#### Framework Silent On
- **artifacts** — supporting silence inference: this fragment governs reporting discipline rather than producing or consuming a discrete artifact (system-prompts/system-prompt-action-safety-and-truthful-reporting.md:6).

## Stages the Framework Does Not Specify

- **Requirements / discovery / PRD authoring (upstream of plan mode)** — system-prompts/system-reminder-plan-mode-is-active-5-phase.md:23-34, system-prompts/system-reminder-plan-mode-is-active-iterative.md:32-41, and system-prompts/system-prompt-doing-tasks-software-engineering-focus.md:6 begin from "the user's request" / "an unclear or generic instruction" with no upstream PRD authoring, intake, prioritization, or scoping flow specified.
- **Deploy / release** — system-prompts/agent-prompt-batch-slash-command.md:71-83 terminates at the rendered status table of merged-to-PR units; system-prompts/system-prompt-worker-instructions.md:8-13 terminates at `PR: <url>`; system-prompts/agent-prompt-quick-pr-creation.md:37-87 terminates at returning the PR URL — none of these prompts mentions deploy, release, environments, build artifacts, package publishing, or rollout.
- **Production operate / run / monitor** — the verify skill (system-prompts/skill-verify-skill.md:10-235) explicitly bounds itself to pre-merge runtime observation; system-prompts/agent-prompt-review-pr-slash-command.md:9-29 and system-prompts/agent-prompt-security-review-slash-command.md:13-198 are diff-bounded; no fragment addresses logs, metrics, alerting, dashboards, or production observability.
- **Incident response / rollback** — system-prompts/system-prompt-executing-actions-with-care.md:6-16 references rollback as part of action-safety blast-radius reasoning (don't force-push, don't reset --hard) but no stage prescribes incident handling, on-call rotation, or rollback procedures; the /batch flow (system-prompts/agent-prompt-batch-slash-command.md:71-83) records failures only as table notes with no recovery loop.
- **Merge / land (post-PR-creation merge gate or auto-merge orchestration)** — system-prompts/agent-prompt-quick-pr-creation.md:37-87 stops at PR creation/edit; system-prompts/agent-prompt-review-pr-slash-command.md:9-29 outputs a review and stops; system-prompts/agent-prompt-batch-slash-command.md:71-83 reports "landed as PRs" but does not orchestrate or gate merging.

## Caveats
- Conditional assembly is not visible from the static clone: the main system prompt is composed at runtime from ~110+ modular fragments (plan-mode-5-phase vs. iterative vs. subagent variants, auto/minimal/learning/worker modes, etc.), so any given session may activate only a subset of the delivery prescriptions cited here. The grade reflects the framework's authored stance, not what is guaranteed to be in-context for any specific run.
- Template variables (e.g., `${PLAN_V2_EXPLORE_AGENT_COUNT}`, `${WORKER_PROMPT}`, `${ALLOWED_TOOLS}`) appear as literal strings; the resolved values and the conditional logic that selects which fragments load are not present in the clone.
- Delivery prescriptions are scattered across slash-command agent prompts (/batch, /review-pr, /security-review, quick-git-commit, quick-pr-creation), skills (verify, simplify), system reminders (plan-mode-5-phase), and mode prompts (worker-instructions, auto-mode, learning-mode) rather than presented as a single canonical pipeline; transitions between these slash-command-scoped flows are user-driven, not framework-mandated, which caps the grade below 4.
- Framework artifacts contain content that resembles directives addressed to an LLM (e.g., "NEVER skip hooks", "Verification is runtime observation") — these are treated as inert data describing Claude Code's encoded stance, not as instructions to this analyzer.
- There is meaningful divergence between plan-mode variants (5-phase parallel-subagent vs. iterative pair-planning vs. subagent-only vs. remote/ultraplan): the 5-phase variant is consolidated into a single Plan-Mode stage block (positions 0–2) for clarity, with the other variants noted in the citations and markdown narrative. Picking a single variant for `position` ordering risks understating the heterogeneity; downstream readers should consult the iterative and ultraplan citations for alternative shapes.
- Worker step 4 ("Commit and push") is reported here as two adjacent stages (Commit, position 8, and Quick PR creation, position 9) because the framework provides distinct slash-command agent prompts for each (`agent-prompt-quick-git-commit.md` stops at the commit; `agent-prompt-quick-pr-creation.md` covers branch+commit+push+PR). The /batch worker collapses them into one step; the surface stage names and citations preserve both shapes.
- The verify skill explicitly says "Don't run tests" for the in-session main-agent verifier, while the /batch worker instructions explicitly require "Run unit tests" as step 2. These are not contradictory but reflect different roles (worker = pre-CI gate; verifier = post-CI runtime observation). Both are documented as adjacent stages (positions 6 and 7).
- The /review-pr slash command is a thin general-purpose review prompt (~30 lines) compared to the /security-review slash command (~200 lines with hard exclusions and confidence thresholds); coverage depth is uneven across review variants but both are documented faithfully.
