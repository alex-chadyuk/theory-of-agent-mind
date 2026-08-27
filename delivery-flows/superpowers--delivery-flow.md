# Delivery Flow Report: Superpowers

## Metadata
- **Name**: Superpowers
- **Version**: 5.0.6
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/superpowers
- **Date Analyzed**: 2026-05-10
- **Analyzer Skill**: analyzing-delivery-flow
- **Analyzer Agent**: delivery-flow-analyzer
- **Mode**: full
- **Narrowed To**: n/a
- **Consents Granted**:
  - none — run completed from local sources

## Delivery-Orientation Assessment

- **Grade**: 4 — **delivery-prescriptive**

### Rationale (per dimension)
- **Intent clarity**: README and `using-superpowers` explicitly declare a "complete software development workflow" with mandatory skill invocation and a named 7-step Basic Workflow.
- **Stage coverage**: Covers design, isolation, planning, execution, TDD, debugging, verification, two-stage code review, and branch finishing — most of an end-to-end delivery flow short of post-merge operate/runtime.
- **Stance strength**: Heavily prescriptive: "Iron Law", "No exceptions", `<HARD-GATE>`, `<EXTREMELY-IMPORTANT>`, explicit Forbidden/Never lists, and rationalization-rebuttal tables in nearly every core skill.
- **Transition specificity**: Stage-to-stage hand-offs are named explicitly (REQUIRED SUB-SKILL pointers, terminal-state flowchart nodes, user-approval gates, status protocols `DONE` / `DONE_WITH_CONCERNS` / `BLOCKED` / `NEEDS_CONTEXT`) rather than left implicit.

### Citations
- README.md:1-15 — "complete software development workflow for your coding agents" framing
- README.md:101-117 — explicit numbered Basic Workflow listing brainstorming → using-git-worktrees → writing-plans → subagent-driven-development/executing-plans → test-driven-development → requesting-code-review → finishing-a-development-branch
- skills/using-superpowers/SKILL.md:10-26 — `<EXTREMELY-IMPORTANT>` mandatory invocation, instruction-priority hierarchy
- skills/brainstorming/SKILL.md:12-14 — `<HARD-GATE>` blocking implementation before approved design
- skills/test-driven-development/SKILL.md:32-46 — Iron Law and "Delete means delete"
- skills/verification-before-completion/SKILL.md:17-38 — completion-claim gate
- skills/writing-plans/SKILL.md:134-152 — REQUIRED SUB-SKILL handoff to subagent-driven-development / executing-plans
- skills/subagent-driven-development/SKILL.md:42-85 — full process flowchart with two-stage review and terminal handoff to finishing-a-development-branch
- skills/finishing-a-development-branch/SKILL.md:50-62 — exactly-four-options structured terminal

## Framework Intent

- **Targets**: domain-agnostic; greenfield-and-maintenance feature work in a single git repo

### Summary
Superpowers positions itself as a "complete software development workflow for coding agents" built from composable skills that auto-activate. It targets feature-level software changes (new features, bug fixes, refactors) inside a project's git repository, on any tech stack, executed by a coding agent with subagent-spawning capability.

### How Intent Shapes the Flow
Because the stated intent is to convert ad-hoc agent coding into a disciplined process, the encoded flow opens with a non-negotiable design stage (`brainstorming` with a `<HARD-GATE>` forbidding code before user-approved design) and ends inside the repository at a `finishing-a-development-branch` stage that presents four structured choices: merge / PR / keep / discard. The intent shapes both the entry artifact (a saved spec at `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`) and the terminal artifact (a merged or PR'd branch) directly from the "workflow for coding agents" framing — no stage exists outside the repo, and no stage exists upstream of the user's expressed idea.

### Citations
- README.md:1-16 — "complete software development workflow" + skill auto-activation
- README.md:101-117 — Basic Workflow numbered 1-7
- skills/brainstorming/SKILL.md:12-14 — `<HARD-GATE>`
- skills/brainstorming/SKILL.md:108-115 — spec save path
- skills/finishing-a-development-branch/SKILL.md:50-62 — exactly four terminal options
- package.json:1-7 — single npm-style package shipped as a Claude Code / Cursor / OpenCode plugin

## Encoded Delivery Flow

### Stage 1: using-superpowers (session bootstrap)

- **Position**: 1

#### Expected Behavior
Before any response or action on a user message, the agent must check for relevant skills and invoke them via the Skill tool — even a 1% chance a skill applies makes invocation mandatory. Process skills (brainstorming, debugging) are invoked before implementation skills. The session-start hook eagerly injects this skill's content wrapped in `<EXTREMELY_IMPORTANT>` tags so the rule is in context from turn one.
- **Citations**: skills/using-superpowers/SKILL.md:10-16, 42-74, 96-103; hooks/hooks.json:1-16; hooks/session-start:17-35
- **Inference?** No

#### Artifacts
- **Injected `<EXTREMELY_IMPORTANT>` session context (full `using-superpowers` SKILL.md)** (produced)
  - **Citations**: hooks/session-start:17-35; hooks/hooks.json:1-16
  - **Inference?** No
- **TodoWrite todo list (one item per skill checklist item)** (produced)
  - **Citations**: skills/using-superpowers/SKILL.md:55-72
  - **Inference?** No

#### Roles
- **Coding agent (controller)** (agent) — Citations: skills/using-superpowers/SKILL.md:42-74 — Inference? No
- **User** (human) — Citations: skills/using-superpowers/SKILL.md:18-26, 113-115 — Inference? No
- **Subagent (suppressed at this stage via `<SUBAGENT-STOP>`)** (agent) — Citations: skills/using-superpowers/SKILL.md:6-8 — Inference? No

#### Transitions
- **→ brainstorming** (gate) — Skill flow graph routes any creative-work request through brainstorming before any implementation skill or `EnterPlanMode`. — Citations: skills/using-superpowers/SKILL.md:46-74, 96-103 — Inference? No
- **→ systematic-debugging** (hand-off) — "Fix this bug" routes through debugging first as a process skill before domain skills. — Citations: skills/using-superpowers/SKILL.md:96-103 — Inference? No

#### Framework Silent On
None.

### Stage 2: brainstorming

- **Position**: 2

#### Expected Behavior
Turn an idea into a user-approved spec via Socratic dialogue: explore project context; (optionally) offer a visual companion in its own message; ask one clarifying question at a time; propose 2-3 approaches with a recommendation; present the design in sections sized to complexity and get section-by-section approval; write the design doc; run an inline Spec Self-Review (placeholder/contradiction/scope/ambiguity); then ask the user to review the saved spec before any implementation work begins. A `<HARD-GATE>` forbids invoking implementation skills, writing code, or scaffolding before the user has approved a presented design — explicitly including "simple" projects.
- **Citations**: skills/brainstorming/SKILL.md:1-33, 36-66, 108-136
- **Inference?** No

#### Artifacts
- **Design / spec document at `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` (committed to git)** (produced) — skills/brainstorming/SKILL.md:29-32, 108-114
- **Spec self-review checklist results (inline fixes)** (produced) — skills/brainstorming/SKILL.md:116-124

#### Roles
- **Coding agent (interviewer / spec author)** (agent) — skills/brainstorming/SKILL.md:5-11, 68-93
- **User as approving authority** (human) — skills/brainstorming/SKILL.md:12-14, 126-132

#### Transitions
- **→ writing-plans** (approval) — Terminal state of the brainstorming flow graph is `Invoke writing-plans skill`; skill explicitly forbids invoking any other implementation skill. Gated on user approval of both the per-section design and the written spec file. — skills/brainstorming/SKILL.md:44-66, 126-136

#### Framework Silent On
None.

### Stage 3: using-git-worktrees (workspace isolation)

- **Position**: 3

#### Expected Behavior
Before any implementation tasks, set up an isolated git worktree on a new branch. Select directory by priority (`.worktrees/` → `worktrees/` → CLAUDE.md preference → ask user); for project-local directories, verify the directory is gitignored (and add+commit a `.gitignore` line if not). Auto-detect and run project setup (`npm`/`cargo`/`pip`/`poetry`/`go`), then verify a clean test baseline before proceeding; if baseline tests fail, report and ask before continuing.
- **Citations**: skills/using-git-worktrees/SKILL.md:1-50, 52-143, 194-209
- **Inference?** No

#### Artifacts
- **Isolated git worktree directory with new feature branch** (produced) — skills/using-git-worktrees/SKILL.md:76-99
- **`.gitignore` entry for the worktree directory (when missing)** (produced) — skills/using-git-worktrees/SKILL.md:62-69
- **Clean test-baseline verification report** (produced) — skills/using-git-worktrees/SKILL.md:120-143

#### Roles
- **Coding agent (workspace setup)** (agent) — skills/using-git-worktrees/SKILL.md:76-143
- **User (consulted on directory ambiguity / baseline failure)** (human) — skills/using-git-worktrees/SKILL.md:39-50, 131-135

#### Transitions
- **→ writing-plans** (gate) — Worktree is REQUIRED before subagent-driven-development and executing-plans, and is invoked from brainstorming/writing-plans. — skills/using-git-worktrees/SKILL.md:210-218; skills/writing-plans/SKILL.md:16-17

#### Framework Silent On
None.

### Stage 4: writing-plans

- **Position**: 4

#### Expected Behavior
With an approved spec and a worktree, write a complete implementation plan written for "an enthusiastic junior engineer with poor taste, no judgement, no project context, and an aversion to testing". Map file structure first, then decompose into bite-sized tasks of 2-5 minutes each, where every step contains exact paths, complete code, exact verification commands with expected output, and commits. Forbid placeholders (TBD, "similar to Task N", etc.). Run an inline Self-Review (spec coverage, placeholder scan, type consistency) and fix issues inline. Then offer the user a choice between subagent-driven (recommended) and inline `executing-plans`.
- **Citations**: skills/writing-plans/SKILL.md:1-21, 26-104, 106-132, 134-152
- **Inference?** No

#### Artifacts
- **Implementation plan at `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md` with checkbox-style task steps** (produced) — skills/writing-plans/SKILL.md:18-21, 46-104
- **Spec document (consumed)** (consumed) — skills/writing-plans/SKILL.md:22-25, 122-132
- **Plan self-review results (inline fixes)** (produced) — skills/writing-plans/SKILL.md:122-132

#### Roles
- **Coding agent (plan author)** (agent) — skills/writing-plans/SKILL.md:9-21
- **User (chooses execution mode after plan is written)** (human) — skills/writing-plans/SKILL.md:134-152

#### Transitions
- **→ subagent-driven-development** (approval) — REQUIRED SUB-SKILL when user picks Subagent-Driven (recommended); CHANGELOG 5.0.6 confirms user choice was restored. — skills/writing-plans/SKILL.md:134-152; CHANGELOG.md:12-14
- **→ executing-plans** (approval) — REQUIRED SUB-SKILL when user picks Inline Execution (or runs on a non-subagent harness like Gemini CLI). — skills/writing-plans/SKILL.md:150-152; skills/executing-plans/SKILL.md:12-14

#### Framework Silent On
None.

### Stage 5a: subagent-driven-development (per-task implementation with two-stage review)

- **Position**: 5

#### Expected Behavior
Read the plan once and extract all tasks with full text into TodoWrite. For each task, dispatch a fresh implementer subagent (`general-purpose`, model selected per complexity) with the full task text + scene-setting context (never a file reference); the implementer asks any blocking questions, then implements with TDD, self-reviews, commits. Then dispatch a spec compliance reviewer subagent (must independently re-read the code, distrust the implementer's report, flag missing AND extra work) — loop until ✅. Then dispatch a code quality reviewer subagent (`superpowers:code-reviewer`) — loop until ✅. Mark task complete; never run two implementer subagents in parallel; never skip either review or their re-review loops. After all tasks: dispatch a final code reviewer for the whole implementation, then hand off to `finishing-a-development-branch`.
- **Citations**: skills/subagent-driven-development/SKILL.md:5-11, 42-85, 87-118, 234-265
- **Inference?** No

#### Artifacts
- **TodoWrite task list (extracted from plan)** (produced) — skills/subagent-driven-development/SKILL.md:61-62
- **Implementation plan (consumed)** (consumed) — skills/subagent-driven-development/SKILL.md:61-62, 240-243
- **Per-task git commits + tests** (produced) — skills/subagent-driven-development/SKILL.md:70-71; skills/subagent-driven-development/implementer-prompt.md:30-50
- **Implementer status report (`DONE` / `DONE_WITH_CONCERNS` / `BLOCKED` / `NEEDS_CONTEXT`)** (produced) — skills/subagent-driven-development/SKILL.md:103-118; skills/subagent-driven-development/implementer-prompt.md:100-113
- **Spec compliance review report** (produced) — skills/subagent-driven-development/spec-reviewer-prompt.md:21-61
- **Code quality review report** (produced) — skills/subagent-driven-development/code-quality-reviewer-prompt.md:1-26; skills/requesting-code-review/code-reviewer.md:1-110

#### Roles
- **Controller (coordinating coding agent)** (agent) — skills/subagent-driven-development/SKILL.md:5-13
- **Implementer subagent (general-purpose, fresh per task, TDD)** (agent) — skills/subagent-driven-development/SKILL.md:44-71; implementer-prompt.md:1-50
- **Spec compliance reviewer subagent (skeptical, distrusts implementer's report)** (agent) — skills/subagent-driven-development/spec-reviewer-prompt.md:21-37
- **Code quality reviewer subagent (`superpowers:code-reviewer` agent type)** (agent) — code-quality-reviewer-prompt.md:9-26; agents/code-reviewer.md:1-48
- **User (escalation target when controller can't unblock)** (human) — skills/subagent-driven-development/SKILL.md:112-118

#### Transitions
- **→ test-driven-development** (gate) — TDD is REQUIRED for every implementer subagent within each task. — skills/subagent-driven-development/SKILL.md:272-275; skills/test-driven-development/SKILL.md:32-46
- **→ verification-before-completion** (gate) — Required before any completion claim or task transition. — skills/verification-before-completion/SKILL.md:17-38, 118-132
- **→ requesting-code-review (two-stage review loop)** (gate) — Spec compliance first, then code quality; never start code quality before spec compliance ✅; never advance with open issues. — skills/subagent-driven-development/SKILL.md:234-265; skills/requesting-code-review/SKILL.md:10-50
- **→ systematic-debugging** (hand-off) — Required when tests fail or unexpected behavior surfaces during implementation. — skills/systematic-debugging/SKILL.md:17-46
- **→ finishing-a-development-branch** (hand-off) — Terminal node of the SDD process flow after a final whole-implementation code review. — skills/subagent-driven-development/SKILL.md:63-84, 267-272

#### Framework Silent On
None.

### Stage 5b: executing-plans (alternative inline execution)

- **Position**: 5

#### Expected Behavior
Alternative path used on harnesses without subagent support (or by user choice). Read the plan, review it critically, raise concerns with the human partner before starting; otherwise create TodoWrite and execute tasks one at a time, marking in-progress, following each step exactly, running specified verifications, and stopping immediately on blockers/unclear instructions/repeated verification failures rather than guessing. After all tasks complete and verified, hand off to `finishing-a-development-branch`. The skill explicitly tells the user that Superpowers works much better with subagent-capable platforms.
- **Citations**: skills/executing-plans/SKILL.md:1-72
- **Inference?** No

#### Artifacts
- **Implementation plan (consumed)** (consumed) — skills/executing-plans/SKILL.md:18-22
- **TodoWrite task tracker** (produced) — skills/executing-plans/SKILL.md:21-22
- **Per-step verification output and commits** (produced) — skills/executing-plans/SKILL.md:24-31

#### Roles
- **Coding agent (single-thread executor, no subagents)** (agent) — skills/executing-plans/SKILL.md:12-14
- **User / human partner (raises plan concerns, unblocks blockers)** (human) — skills/executing-plans/SKILL.md:20-22, 40-49

#### Transitions
- **→ finishing-a-development-branch** (hand-off) — REQUIRED SUB-SKILL after all tasks complete and verified. — skills/executing-plans/SKILL.md:32-37

#### Framework Silent On
None.

### Stage 6: test-driven-development (cross-cutting discipline within implementation)

- **Position**: 6

#### Expected Behavior
RED-GREEN-REFACTOR is mandatory for all production code (features, bug fixes, refactors, behavior changes; only throwaway prototypes / generated code / config files are permitted exceptions, and only after asking the human partner). Iron Law: "NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST". Watching the test fail is mandatory; code written before its test must be deleted ("Delete means delete"). Tests must use real code (mocks only if unavoidable), test behavior not mocks, and the framework provides an 11-row rationalization-rebuttal table to harden the rule against being skipped.
- **Citations**: skills/test-driven-development/SKILL.md:5-46, 108-196, 256-289
- **Inference?** No

#### Artifacts
- **Failing test (RED) before implementation** (produced) — skills/test-driven-development/SKILL.md:71-119
- **Test-suite output (RED then GREEN evidence)** (produced) — skills/test-driven-development/SKILL.md:113-180

#### Roles
- **Implementer subagent / coding agent** (agent) — skills/test-driven-development/SKILL.md:5-46; skills/subagent-driven-development/SKILL.md:272-275
- **Human partner (exception-grant authority for prototypes / generated code / config)** (human) — skills/test-driven-development/SKILL.md:23-30, 366-371

#### Transitions
- **→ verification-before-completion** (gate) — Watching each test fail for the expected reason and re-running before completion claims feeds directly into the verification-before-completion gate. — skills/test-driven-development/SKILL.md:327-340; skills/verification-before-completion/SKILL.md:17-38

#### Framework Silent On
None.

### Stage 7: systematic-debugging (cross-cutting, invoked on any technical issue)

- **Position**: 7

#### Expected Behavior
Iron Law: "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST". Four mandatory sequential phases: (1) Root Cause Investigation — read errors carefully, reproduce consistently, check recent changes, gather evidence at each component boundary in multi-component systems, trace data flow backward to source; (2) Pattern Analysis — find working examples, compare references completely, identify all differences; (3) Hypothesis & Testing — single hypothesis, smallest possible test, one variable at a time; (4) Implementation — create a failing test that reproduces the bug, fix root cause not symptom, verify; if 3+ fixes have failed, STOP and question the architecture with the human partner.
- **Citations**: skills/systematic-debugging/SKILL.md:5-46, 47-213
- **Inference?** No

#### Artifacts
- **Diagnostic instrumentation / boundary logs across components** (produced) — skills/systematic-debugging/SKILL.md:73-108
- **Failing test reproducing the bug** (produced) — skills/systematic-debugging/SKILL.md:172-180
- **Single-fix commit addressing the root cause** (produced) — skills/systematic-debugging/SKILL.md:181-198

#### Roles
- **Coding agent (debugger)** (agent) — skills/systematic-debugging/SKILL.md:47-198
- **Human partner (escalation when 3+ fixes fail / architectural rethink)** (human) — skills/systematic-debugging/SKILL.md:199-213, 234-244

#### Transitions
- **→ test-driven-development** (gate) — Phase 4 requires a failing test reproducing the bug via TDD. — skills/systematic-debugging/SKILL.md:172-180, 286-289
- **→ verification-before-completion** (gate) — Required before any "success" claim post-fix. — skills/systematic-debugging/SKILL.md:288-289

#### Framework Silent On
None.

### Stage 8: verification-before-completion (cross-cutting completion gate)

- **Position**: 8

#### Expected Behavior
Iron Law: "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE". Before any phrase implying success/satisfaction (including "looks good", "should pass", "done", "great") the agent must (1) identify the proving command, (2) run the full command fresh, (3) read full output / exit code / failure count, (4) verify the output confirms the claim, and only then state the claim with evidence. Specifically forbids trusting agent success reports — VCS diffs must be checked. Regression tests require a red-green-revert-red-restore-green cycle, not a single passing run.
- **Citations**: skills/verification-before-completion/SKILL.md:5-50, 76-132
- **Inference?** No

#### Artifacts
- **Fresh verification command output (test runner / build / exit code)** (produced) — skills/verification-before-completion/SKILL.md:26-50
- **Requirements checklist verified line-by-line against plan** (produced) — skills/verification-before-completion/SKILL.md:44-50, 96-101

#### Roles
- **Coding agent (and any subagent before reporting `DONE`)** (agent) — skills/verification-before-completion/SKILL.md:118-132

#### Transitions
- **→ requesting-code-review** (gate) — Verification must precede any commit / PR / task-completion / agent-delegation event. — skills/verification-before-completion/SKILL.md:118-132

#### Framework Silent On
None.

### Stage 9: requesting-code-review

- **Position**: 9

#### Expected Behavior
Get `BASE_SHA` / `HEAD_SHA`, then dispatch a `superpowers:code-reviewer` subagent using the `code-reviewer.md` template, passing precisely-crafted context (no session history). Reviewer evaluates strengths, then categorized issues (Critical / Important / Minor) and a Ready-to-merge verdict. Mandatory after each task in subagent-driven development, after major features, and before merge to main; reviews are early and often. Act on feedback by severity: fix Critical immediately, Important before proceeding, note Minor for later — and push back with technical reasoning if the reviewer is wrong. The receiving-code-review skill governs response: read fully, restate / verify / evaluate / respond / implement one item at a time. Forbids "You're absolutely right!" and other performative agreement.
- **Citations**: skills/requesting-code-review/SKILL.md:1-50, 78-105; skills/requesting-code-review/code-reviewer.md:1-110; skills/receiving-code-review/SKILL.md:5-50, 60-130
- **Inference?** No

#### Artifacts
- **Code review report (Strengths / Critical / Important / Minor / Recommendations / Assessment)** (produced) — skills/requesting-code-review/code-reviewer.md:62-110; agents/code-reviewer.md:8-48
- **Git diff between `BASE_SHA` and `HEAD_SHA`** (consumed) — skills/requesting-code-review/code-reviewer.md:20-30

#### Roles
- **Controller (dispatches reviewer)** (agent) — skills/requesting-code-review/SKILL.md:9-49
- **`superpowers:code-reviewer` subagent** (agent) — agents/code-reviewer.md:1-48

#### Transitions
- **→ receiving-code-review** (hand-off) — Required before any implementation of suggestions; governs response patterns and forbids performative agreement. — skills/receiving-code-review/SKILL.md:5-50, 60-130
- **→ finishing-a-development-branch** (gate) — After all tasks pass both review stages and a final whole-implementation review. — skills/subagent-driven-development/SKILL.md:63-84

#### Framework Silent On
None.

### Stage 10: finishing-a-development-branch

- **Position**: 10

#### Expected Behavior
Verify the project's full test suite passes (cannot proceed if any test fails); determine the base branch (`main`/`master`); present exactly four structured options with no extra explanation: (1) Merge back to base locally, (2) Push and create a Pull Request, (3) Keep the branch as-is, (4) Discard. Execute the chosen option — verifying tests on merged result for option 1, creating a `gh` PR with a Summary + Test Plan body for option 2, requiring a typed `discard` confirmation for option 4 — then clean up the worktree only for options 1 and 4.
- **Citations**: skills/finishing-a-development-branch/SKILL.md:5-150, 152-200
- **Inference?** No

#### Artifacts
- **Local merge to base branch (option 1) or open Pull Request on remote (option 2)** (produced) — skills/finishing-a-development-branch/SKILL.md:67-105
- **PR body with Summary + Test Plan checklist** (produced) — skills/finishing-a-development-branch/SKILL.md:92-104
- **Worktree removal (options 1 and 4 only)** (produced) — skills/finishing-a-development-branch/SKILL.md:136-160

#### Roles
- **Coding agent (closes out the branch)** (agent) — skills/finishing-a-development-branch/SKILL.md:5-50
- **User as approving authority (chooses among the 4 options; types `discard` to confirm option 4)** (human) — skills/finishing-a-development-branch/SKILL.md:50-62, 115-128

#### Transitions
- **→ (terminal)** (other) — Terminal stage of the framework's encoded flow. Output is either a local merge, an open PR, a kept branch, or a discarded branch + cleaned worktree. — skills/finishing-a-development-branch/SKILL.md:50-160

#### Framework Silent On
None.

## Stages the Framework Does Not Specify

- **Production deployment / release** — finishing-a-development-branch terminates at "merge / PR / keep / discard" (skills/finishing-a-development-branch/SKILL.md:50-62) and the README's Basic Workflow stops at branch finishing (README.md:101-117); no release / staging / production-cutover skill exists.
- **Runtime monitoring / observability / on-call** — README's "What's Inside" skills inventory (README.md:119-145) lists only Testing, Debugging, Collaboration, and Meta categories; no observability, alerting, or on-call skill is shipped.
- **Incident response / rollback** — finishing-a-development-branch's red-flags and option list (skills/finishing-a-development-branch/SKILL.md:152-200) cover discard-before-merge but not rollback after merge or release.
- **Security review / threat modeling (as a distinct stage)** — Security is a checklist line inside code review (skills/requesting-code-review/code-reviewer.md:32-62; agents/code-reviewer.md:18-48) rather than a separately scheduled stage.
- **Product discovery / user research (upstream of brainstorming)** — Brainstorming begins from a user-supplied idea and asks clarifying questions about purpose / constraints / success criteria (skills/brainstorming/SKILL.md:5-93); no skill addresses how to source or validate the idea with end users.
- **Stakeholder / multi-team coordination beyond the user-as-approving-authority dyad** — The instruction-priority hierarchy (skills/using-superpowers/SKILL.md:18-26) and the four-option terminal (skills/finishing-a-development-branch/SKILL.md:50-62) presume a single human partner; no multi-stakeholder approval flow is defined.
- **PR review / merge approval (post-PR-creation triage on the remote)** — Option 2 creates a PR (skills/finishing-a-development-branch/SKILL.md:89-105) but the framework only specifies how to *reply* to inline comments via gh (skills/receiving-code-review/SKILL.md:204-209) — it does not specify how the PR is approved, merged, or closed on the remote.
- **Cost / quota / infrastructure provisioning** — Not addressed in the README's skills inventory (README.md:119-145); only model-tier *selection* per subagent role is discussed (skills/subagent-driven-development/SKILL.md:87-101).

## Caveats
- Run was local-only; no outbound consents requested. Any GitHub-hosted resources (issue threads referenced by CHANGELOG, the Claude / Cursor / Codex / OpenCode marketplaces, agentskills.io spec, blog post linked from README, the obra/superpowers-skills repository historically referenced in v2.0 RELEASE-NOTES) were not fetched and are treated only as named references.
- Stage positions are presented as ordinal slots; positions 5 (subagent-driven-development) and 5 (executing-plans) are alternative branches of the same execution slot rather than sequential stages — the user picks one after writing-plans (CHANGELOG 5.0.6 confirms restoration of user choice).
- The framework treats test-driven-development, systematic-debugging, and verification-before-completion as cross-cutting disciplines that are invoked from inside other stages rather than as separately scheduled stages; they are listed as numbered stages here because the framework prescribes substantive expected_behavior, artifacts, roles, and transitions for each, but readers should treat positions 6-8 as in-stage gates rather than free-standing pipeline steps.
- The supplementary structural report at /Users/chadyuk/Dropbox/Code/meta-think/knowledge-base/frameworks/superpowers.md (analyzed 2026-03-31) was used as orientation; all citations in this report are independently re-grounded in superpowers/ source files.
- Visual brainstorming companion (skills/brainstorming/visual-companion.md, scripts/) and the skills/writing-skills meta-skill — which governs how the framework develops itself — are not modeled as delivery stages in this report; they are tooling for the brainstorming stage and a self-hosting meta-process respectively.
- On non-Claude-Code platforms (Gemini CLI, OpenCode, Codex), some stages degrade — e.g., Gemini lacks subagent support and falls back to executing-plans rather than subagent-driven-development. Documented in RELEASE-NOTES.md but not modeled as a separate stage.
- The framework's `<SUBAGENT-STOP>` mechanism means dispatched subagents do NOT recursively re-enter using-superpowers; therefore, within-task subagent behavior (TDD, self-review) is governed by the dispatching prompt rather than by re-running the whole pipeline.
