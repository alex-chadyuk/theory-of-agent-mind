# Delivery Flow Report: PRD-Taskmaster

## Metadata
- **Name**: PRD-Taskmaster
- **Version**: 3.0.0
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster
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
- **Intent clarity**: SKILL.md and README declare an explicit posture ("Planning is 95% of the work", "Quality Over Speed", "Taskmaster Required: Blocks if not detected") and pin the skill to a 12-step workflow plus four named execution modes.
- **Stage coverage**: Heavily front-loaded coverage of plan-and-validate (preflight, discovery, generate, validate, parse/expand, test-task insertion, tracking-script setup, host-context injection); execution coverage exists but is mode-selectable; release/operate/monitor are entirely absent.
- **Stance strength**: Strongly prescriptive at upstream gates — Taskmaster detection hard-blocks, NEEDS_WORK is "strongly recommend fixing", host-project CLAUDE.md template uses "MANDATORY", "Always Do / Never Do", and a hardcoded VAGUE_WORDS list — but downstream the framework offers a four-mode ladder (Sequential / Parallel / Full Autonomous / Manual) and degrades to a handoff option.
- **Transition specificity**: Each step ends with an explicit "Then proceed to Step N" or routes via a preflight-JSON branch; gates are concrete (Taskmaster detection at Step 3; PRD grade at Step 7; user-test cadence every 5 tasks; checkpoint tag per task), but post-PR/release transitions are absent because the framework terminates at autonomous execution or a handoff message.

### Citations
- SKILL.md:34-39 — "Core Principles" (Quality Over Speed, Taskmaster Required, Validation-Driven, User Testing Checkpoints every 5 tasks)
- SKILL.md:42-256 — the 12-step workflow that constitutes the spine of the encoded flow
- SKILL.md:76-86 — Step 3 "No proceeding without taskmaster detected" hard gate
- SKILL.md:149-165 — Step 7 grading gate (EXCELLENT/GOOD/ACCEPTABLE/NEEDS_WORK) and the three-option remediation prompt
- SKILL.md:236-248 — four execution modes with a recommendation heuristic
- SKILL.md:259-292 — Execution-mode rules (datetime tracking, branch-per-task, checkpoint tag, rollback hook)
- script.py:255-498 — the 13 quality checks calibrated to the comprehensive PRD scaffold
- script.py:501-512 — task-count formula `ceil(requirements * 1.5)` clamped [10, 40]
- script.py:514-563 — USER-TEST checkpoint generator (every 5 tasks)
- templates/CLAUDE.md.template:54-95 — MANDATORY TDD-first cycle written into the host project
- README.md:472-475 — "Planning is 95% of the work" tagline
- README.md:188-294 — what the PRD pipeline produces (PRD, taskmaster scaffold, CLAUDE.md, validation report)

## Framework Intent

- **Targets**: greenfield-and-incremental feature work in software projects (primarily web/API, per the README's stated test bias), domain-agnostic in principle but Taskmaster-coupled in practice

### Summary
PRD-Taskmaster positions itself as an "AI product manager" that converts a half-formed feature idea into a comprehensive, automatically validated PRD and an exploded Taskmaster task graph, optionally followed by autonomous or assisted execution. Its theory of delivery is upstream-heavy: most of its mechanism is dedicated to producing a high-quality plan, with execution treated as a follow-on that can be handed off to Taskmaster or driven autonomously through one of four named modes.

### How Intent Shapes the Flow
The "Planning is 95% of the work" intent (SKILL.md:34, README.md:472-475) materializes as a hard-blocking Taskmaster detection gate (SKILL.md:76-86), a 13-question discovery interview before any writing happens (SKILL.md:89-115), a 13-check automated PRD validator with a NEEDS_WORK-blocks recommendation (script.py:255-498; SKILL.md:149-165), and a USER-TEST checkpoint inserted every 5 tasks (script.py:514-563; SKILL.md:191-202) so that even autonomous execution is forced back to a human at regular intervals. The same intent is then re-expressed inside the host project: Step 10.5 writes a TDD-first CLAUDE.md template (templates/CLAUDE.md.template:54-95) so the downstream coding agent inherits the same plan-then-build discipline.

### Citations
- SKILL.md:34-39 — Core Principles (planning supremacy, Taskmaster required, validation-driven, USER-TEST every 5 tasks)
- SKILL.md:1-17 — front-matter description ("Smart PRD generator with TaskMaster integration")
- SKILL.md:76-86 — Step 3 hard-block on Taskmaster detection
- SKILL.md:89-115 — 13 discovery questions in 4 buckets
- SKILL.md:149-165 — Step 7 validation gate with grading
- SKILL.md:191-202 — Step 9 USER-TEST insertion every 5 tasks
- script.py:255-498 — 13 automated checks
- script.py:514-563 — USER-TEST template generator
- templates/CLAUDE.md.template:54-95 — TDD-first MANDATORY cycle written to host project
- README.md:13-37 — "AI product manager that asks the right questions, writes comprehensive specs, and sets you up for successful implementation"
- README.md:472-475 — "Planning is 95% of the work" philosophy

## Encoded Delivery Flow

### Stage 1: Preflight & Resume Detection

- **Position**: 1

#### Expected Behavior
The skill begins by running `script.py preflight`, which emits a JSON object summarizing the host environment: whether `.taskmaster/` exists, whether a PRD file is present and where, the count of tasks and their done/pending split, the detected Taskmaster method (`mcp` / `cli` / `none`), whether a `CLAUDE.md` exists in the host project, and whether crash-state state file `execution-state.json` shows an in-progress run. If `has_crash_state` is true the skill must present four resume options to the user (continue, restart task, resume from checkpoint, start fresh) before proceeding to Step 2.
- **Citations**: SKILL.md:44-58; script.py:110-164; script.py:209-226
- **Inference?** No

#### Artifacts
- **Preflight JSON report (with `has_taskmaster`, `prd_path`, `task_count`, `tasks_completed`, `tasks_pending`, `taskmaster_method`, `has_claude_md`, `has_crash_state`, `crash_state`)** (produced)
  - **Citations**: SKILL.md:46-50; script.py:153-164
  - **Inference?** No
- **Crash recovery state file `.taskmaster/state/execution-state.json`** (consumed)
  - **Citations**: script.py:209-226
  - **Inference?** No

#### Roles
- **Coding agent (skill controller)** (agent)
  - **Citations**: SKILL.md:21-22 ("AI handles judgment ...; script handles mechanics")
  - **Inference?** No
- **User (presented with resume options when crash state detected)** (human)
  - **Citations**: SKILL.md:52-57
  - **Inference?** No

#### Transitions
- **→ Detect Existing PRD** (other)
  - Unconditional handoff: "Then proceed to Step 2." When crash state is present, the resume prompt is resolved before the transition fires.
  - **Citations**: SKILL.md:58
  - **Inference?** No

#### Framework Silent On
None.

### Stage 2: Detect Existing PRD

- **Position**: 2

#### Expected Behavior
Using the preflight JSON, the skill checks whether `prd_path` is non-null and `task_count > 0`. If a PRD is found, the agent uses `AskUserQuestion` to offer four branches: **Execute** (skip directly to Step 11 / autonomous-vs-handoff), **Update** (edit and re-parse), **Replace** (back up the existing PRD via `script.py backup-prd` and start a fresh build), or **Review** (display summary and exit the skill). If no PRD is found the flow proceeds to Step 3.
- **Citations**: SKILL.md:60-72; script.py:607-624
- **Inference?** No

#### Artifacts
- **Branching decision (one of: execute / update / replace / review / proceed-to-Step-3)** (produced)
  - **Citations**: SKILL.md:66-72
  - **Inference?** No
- **Timestamped PRD backup file `prd-backup-YYYYMMDD-HHMMSS.md`** (produced)
  - **Citations**: SKILL.md:69; script.py:607-624
  - **Inference?** No

#### Roles
- **Coding agent (offers structured choice via AskUserQuestion)** (agent)
  - **Citations**: SKILL.md:66
  - **Inference?** No
- **User (selects which of the four branches to take)** (human)
  - **Citations**: SKILL.md:66-71
  - **Inference?** No

#### Transitions
- **→ Choose Next Action** (hand-off)
  - "Execute tasks ... (skip to Step 11)" — bypasses generation when an approved PRD already exists.
  - **Citations**: SKILL.md:67
  - **Inference?** No
- **→ Generate PRD** (other)
  - Update branch loops back to editing the existing PRD; replace branch backs up and rebuilds. Both routes terminate at PRD generation.
  - **Citations**: SKILL.md:68-69
  - **Inference?** No
- **→ (terminal — Review)** (other)
  - Review branch displays a summary and exits the skill.
  - **Citations**: SKILL.md:70
  - **Inference?** No
- **→ Detect Taskmaster** (other)
  - "If no PRD found: Proceed to Step 3."
  - **Citations**: SKILL.md:72
  - **Inference?** No

#### Framework Silent On
None.

### Stage 3: Detect Taskmaster

- **Position**: 3

#### Expected Behavior
The skill reads `taskmaster_method` from the preflight JSON (or re-runs `detect-taskmaster`). If the method is `none`, the skill blocks and shows installation instructions for the MCP Task-Master-AI server (preferred) or the `task-master-ai` npm CLI, then waits for the user to install and reconfirm before re-running `script.py detect-taskmaster`. Detection logic prefers MCP over CLI: it checks several known MCP config paths for any server whose name contains "task-master", and falls back to PATH lookup for a `taskmaster` binary. The framework explicitly states "No proceeding without taskmaster detected."
- **Citations**: SKILL.md:76-86; script.py:167-206; script.py:229-232
- **Inference?** No

#### Artifacts
- **Taskmaster detection JSON `{method, version, path}`** (produced)
  - **Citations**: script.py:200-206
  - **Inference?** No
- **Installation instructions output (when `none`)** (produced)
  - **Citations**: SKILL.md:80-83
  - **Inference?** No

#### Roles
- **Coding agent (detection executor and gatekeeper)** (agent)
  - **Citations**: SKILL.md:76-86; script.py:229-232
  - **Inference?** No
- **User (must install Taskmaster MCP or CLI to clear the gate)** (human)
  - **Citations**: SKILL.md:80-83
  - **Inference?** No

#### Transitions
- **→ Discovery Questions** (gate)
  - "No proceeding without taskmaster detected." Once `mcp` or `cli` is returned, flow advances to Step 4. The gate is hard: there is no override path documented.
  - **Citations**: SKILL.md:84-86
  - **Inference?** No

#### Framework Silent On
None.

### Stage 4: Discovery Questions

- **Position**: 4

#### Expected Behavior
The agent asks 13 structured discovery questions in four buckets — Essential×5 (problem, audience, solution, success metrics, constraints), Technical×4 (codebase greenfield/brownfield, tech stack, integrations, performance), Taskmaster-specific×3 (prior taskmaster usage, complexity, timeline), and Open-ended×1 (anything else). Questions are delivered via `AskUserQuestion` for structured input. If the user provides minimal answers the agent is told to "use best guesses and document assumptions" — i.e., smart defaults rather than blocking on completeness.
- **Citations**: SKILL.md:89-115
- **Inference?** No

#### Artifacts
- **13 structured discovery answers (with documented assumptions where defaults were applied)** (produced)
  - **Citations**: SKILL.md:89-115
  - **Inference?** No

#### Roles
- **Coding agent (interviewer / smart-default generator)** (agent)
  - **Citations**: SKILL.md:91, 114
  - **Inference?** No
- **User as primary informant** (human)
  - **Citations**: SKILL.md:89-115
  - **Inference?** No

#### Transitions
- **→ Initialize Taskmaster** (other)
  - Implicit linear advance after answers are gathered (the SKILL.md numbered structure proceeds 4 → 5).
  - **Citations**: SKILL.md:118 (Step 5 immediately follows Step 4)
  - **Inference?** Yes — evidence chain: Step 4 has no explicit "proceed to Step N" sentence; the framework's spine is the numbered SKILL.md sequence and Step 5 ("Initialize Taskmaster") is the next gate, conditional only on `.taskmaster/` not already existing.

#### Framework Silent On
None.

### Stage 5: Initialize Taskmaster

- **Position**: 5

#### Expected Behavior
Conditional stage: only runs if `.taskmaster/` doesn't exist (per preflight `has_taskmaster`). The agent invokes `script.py init-taskmaster --method <cli|mcp>`. For CLI, the script directly runs `taskmaster init --yes --store-tasks-in-git --rules=claude` (60s timeout). For MCP, the script returns parameters the AI must pass to the `mcp__task-master-ai__initialize_project` tool (`projectRoot=cwd`, `yes=true`, `storeTasksInGit=true`, `initGit=false`, `rules=["claude"]`). The script does not call MCP itself — that is the AI's responsibility.
- **Citations**: SKILL.md:118-127; script.py:665-706
- **Inference?** No

#### Artifacts
- **`.taskmaster/` project skeleton (docs/, tasks/, notes/, .gitignore)** (produced)
  - **Citations**: SKILL.md:120-126; README.md:208-217
  - **Inference?** No
- **MCP initialization parameter object (returned by script when method=mcp)** (produced)
  - **Citations**: script.py:691-704
  - **Inference?** No

#### Roles
- **Coding agent (invokes script.py and, for MCP, the `mcp__task-master-ai__initialize_project` tool)** (agent)
  - **Citations**: SKILL.md:122-127; script.py:691-704
  - **Inference?** No
- **`script.py` (executes `taskmaster init` on CLI path)** (agent — non-LLM tool)
  - **Citations**: script.py:669-689
  - **Inference?** No

#### Transitions
- **→ Generate PRD** (other)
  - Linear advance to Step 6.
  - **Citations**: SKILL.md:131 (Step 6 follows immediately)
  - **Inference?** Yes — evidence chain: Step 5 is documented as conditional ("Only if `.taskmaster/` doesn't exist") and has no explicit transition sentence; the SKILL.md numbered spine routes Steps 4 → 5 → 6 by ordering.

#### Framework Silent On
None.

### Stage 6: Generate PRD

- **Position**: 6

#### Expected Behavior
The agent loads a PRD template (comprehensive or minimal) via `script.py load-template --type <comprehensive|minimal>`, which returns the file content as a JSON `content` field. The AI then exercises judgment to fill the template using the Step 4 discovery answers — replacing placeholders, expanding examples with project-specific details, and adding technical depth. The completed PRD is written to `.taskmaster/docs/prd.md`. The comprehensive scaffold has 12 sections (Executive Summary through Appendix: Task Breakdown Hints) calibrated to the validator's 13 checks; the minimal template is a much shorter Problem & Solution / Requirements / Technical Notes / Implementation / Out of Scope shape.
- **Citations**: SKILL.md:131-145; script.py:235-252; templates/taskmaster-prd-comprehensive.md:11-24; templates/taskmaster-prd-minimal.md:1-103
- **Inference?** No

#### Artifacts
- **PRD template content (consumed)** (consumed)
  - **Citations**: script.py:235-252; templates/taskmaster-prd-comprehensive.md:1-983; templates/taskmaster-prd-minimal.md:1-103
  - **Inference?** No
- **Discovery answers (consumed)** (consumed)
  - **Citations**: SKILL.md:140-143
  - **Inference?** No
- **Completed PRD at `.taskmaster/docs/prd.md`** (produced)
  - **Citations**: SKILL.md:145
  - **Inference?** No

#### Roles
- **Coding agent (PRD author exercising judgment over scaffold and answers)** (agent)
  - **Citations**: SKILL.md:140-143 ("AI judgment: Fill template with user's answers...")
  - **Inference?** No

#### Transitions
- **→ Validate PRD Quality** (gate)
  - Linear advance to Step 7; PRD quality is then gated by the validator before any task-breakdown work.
  - **Citations**: SKILL.md:149-152
  - **Inference?** No

#### Framework Silent On
None.

### Stage 7: Validate PRD Quality

- **Position**: 7

#### Expected Behavior
The agent runs `script.py validate-prd --input .taskmaster/docs/prd.md`, which executes 13 deterministic checks: 9 "required" checks worth 5 points each (executive summary length, problem-statement user impact, problem-statement business impact, SMART goals, ≥3 acceptance criteria per user story, requirements free of vague language per the hardcoded VAGUE_WORDS list, requirements have priority labels, REQ-NNN numbering, technical considerations address architecture) and 4 "taskmaster-specific" checks worth 3 points each (NFR specific targets, task-breakdown hints, dependencies identified, Out of Scope defined). Vague-language matches deduct up to 5 points. The grade is computed as a percentage: EXCELLENT (≥91%), GOOD (83-90%), ACCEPTABLE (75-82%), NEEDS_WORK (<75%). On warnings the agent offers three options (proceed / auto-fix / fix manually); on NEEDS_WORK the SKILL.md says "strongly recommend fixing before proceeding" — strong but not blocking.
- **Citations**: SKILL.md:149-165; script.py:93-105 (VAGUE_WORDS / VAGUE_PATTERN); script.py:255-498 (validator); reference/validation-checklist.md:1-309
- **Inference?** No

#### Artifacts
- **Validation report JSON (`score`, `max_score`, `percentage`, `grade`, `checks` [13], `warnings`, `vague_penalty`)** (produced)
  - **Citations**: script.py:487-498
  - **Inference?** No
- **Three-option remediation prompt (proceed / auto-fix / fix manually)** (produced)
  - **Citations**: SKILL.md:159-163
  - **Inference?** No
- **PRD file (consumed)** (consumed)
  - **Citations**: SKILL.md:152; script.py:255-261
  - **Inference?** No

#### Roles
- **Coding agent (runs validator, offers remediation options, applies auto-fixes)** (agent)
  - **Citations**: SKILL.md:152, 159-163
  - **Inference?** No
- **`script.py validate-prd` (deterministic scorer)** (agent — non-LLM tool)
  - **Citations**: script.py:255-498
  - **Inference?** No
- **User (chooses among remediation options)** (human)
  - **Citations**: SKILL.md:159-163
  - **Inference?** No

#### Transitions
- **→ Parse & Expand Tasks** (gate)
  - Quality gate: warnings prompt user choice; NEEDS_WORK strongly recommended to fix before proceeding (advisory rather than enforced). On EXCELLENT/GOOD/ACCEPTABLE the flow advances to Step 8.
  - **Citations**: SKILL.md:157-165
  - **Inference?** No

#### Framework Silent On
None.

### Stage 8: Parse & Expand Tasks

- **Position**: 8

#### Expected Behavior
The agent first computes the recommended task count via `script.py calc-tasks --requirements <count>`, which applies `ceil(requirements * 1.5)` clamped to [10, 40]. It then hands off to Taskmaster via either MCP (`mcp__task-master-ai__parse_prd` with `input=".taskmaster/docs/prd.md"`, `numTasks=<recommended>`, `research=true`, then `mcp__task-master-ai__expand_all` with `research=true`) or CLI (`taskmaster parse-prd --input .taskmaster/docs/prd.md --research --num-tasks <recommended>` then `taskmaster expand-all --research`). Task generation itself is delegated to Taskmaster; PRD-Taskmaster's role here is to call the right entry point with the right count.
- **Citations**: SKILL.md:168-188; script.py:501-512
- **Inference?** No

#### Artifacts
- **Task-count recommendation JSON (`requirements_count`, `raw_calculation`, `recommended`, `formula`)** (produced)
  - **Citations**: script.py:501-512
  - **Inference?** No
- **Taskmaster task graph (parsed PRD → tasks → expanded subtasks)** (produced — by Taskmaster)
  - **Citations**: SKILL.md:177-187
  - **Inference?** No
- **PRD `.taskmaster/docs/prd.md` (consumed)** (consumed)
  - **Citations**: SKILL.md:179, 185
  - **Inference?** No

#### Roles
- **Coding agent (calls calc-tasks, then dispatches MCP tool calls or CLI commands)** (agent)
  - **Citations**: SKILL.md:171-187
  - **Inference?** No
- **Taskmaster (MCP server or CLI binary) as external task-breakdown layer** (agent — non-LLM external)
  - **Citations**: SKILL.md:177-187; reference/taskmaster-integration-guide.md:18-30
  - **Inference?** No

#### Transitions
- **→ Insert User Test Tasks** (other)
  - Linear advance to Step 9 once tasks are parsed and expanded.
  - **Citations**: SKILL.md:191-194
  - **Inference?** Yes — evidence chain: Step 8 has no explicit "proceed to Step N" sentence, but the SKILL.md numbered spine and the dependency between USER-TEST insertion and a known total task count make Step 9 the only viable next stage.

#### Framework Silent On
None.

### Stage 9: Insert User Test Tasks

- **Position**: 9

#### Expected Behavior
The agent runs `script.py gen-test-tasks --total <task_count>`, which generates an array of USER-TEST checkpoint task definitions — one for every 5 implementation tasks (i.e., insert-after-task = 5, 10, 15, ...). Each generated task carries a `title`, `description`, `dependencies` (the previous fifth task), `priority=high`, and a `template` body containing prerequisites, a functionality/integration testing checklist, acceptance criteria, a "If Tests Fail" instruction ("Do NOT continue to next tasks until fixed"), and a literal "When Complete: Type 'passed' to continue to next tasks." For each entry the agent then creates the actual Taskmaster task via `mcp__task-master-ai__add_task` (MCP) or `taskmaster add-task` (CLI) with the template as `details` and `priority=high`.
- **Citations**: SKILL.md:191-202; script.py:514-563
- **Inference?** No

#### Artifacts
- **USER-TEST task specifications (one per 5 implementation tasks, with template body)** (produced)
  - **Citations**: script.py:518-563
  - **Inference?** No
- **Persisted USER-TEST tasks in the Taskmaster task graph** (produced)
  - **Citations**: SKILL.md:199-202
  - **Inference?** No

#### Roles
- **Coding agent (calls gen-test-tasks then iterates `add_task` calls)** (agent)
  - **Citations**: SKILL.md:194-202
  - **Inference?** No
- **`script.py gen-test-tasks` (deterministic generator)** (agent — non-LLM tool)
  - **Citations**: script.py:514-563
  - **Inference?** No

#### Transitions
- **→ Setup Tracking Scripts** (other)
  - Linear advance to Step 10.
  - **Citations**: SKILL.md:205-208
  - **Inference?** Yes — evidence chain: Step 9 has no explicit "proceed to Step N" sentence; Step 10 follows numerically and has no preconditions other than `.taskmaster/scripts/` not yet existing.

#### Framework Silent On
None.

### Stage 10: Setup Tracking Scripts

- **Position**: 10

#### Expected Behavior
The agent runs `script.py gen-scripts --output-dir .taskmaster/scripts`, which writes five executable scripts into `.taskmaster/scripts/`: `track-time.py` (start/complete time tracking with UTC ISO timestamps and duration computation), `rollback.sh` (resets to `checkpoint-task-NNN` after creating a `rollback-backup-<ts>` branch), `learn-accuracy.py` (computes average vs estimated durations from time-tracking state), `security-audit.py` (regex-scans `.py/.js/.ts/.tsx/.jsx` files in the project for auth / db / api / encryption / file_upload / environment patterns and emits a checklist), and `execution-state.py` (start/complete/checkpoint state machine for crash recovery). Scripts are written and chmodded 0755.
- **Citations**: SKILL.md:205-211; script.py:566-605; script.py:711-992
- **Inference?** No

#### Artifacts
- **`.taskmaster/scripts/track-time.py`** (produced)
  - **Citations**: script.py:711-760
  - **Inference?** No
- **`.taskmaster/scripts/rollback.sh`** (produced)
  - **Citations**: script.py:762-793
  - **Inference?** No
- **`.taskmaster/scripts/learn-accuracy.py`** (produced)
  - **Citations**: script.py:795-829
  - **Inference?** No
- **`.taskmaster/scripts/security-audit.py`** (produced)
  - **Citations**: script.py:831-911
  - **Inference?** No
- **`.taskmaster/scripts/execution-state.py`** (produced)
  - **Citations**: script.py:913-992
  - **Inference?** No

#### Roles
- **Coding agent (invokes gen-scripts)** (agent)
  - **Citations**: SKILL.md:207-208
  - **Inference?** No
- **`script.py gen-scripts` (deterministic file emitter)** (agent — non-LLM tool)
  - **Citations**: script.py:566-605
  - **Inference?** No

#### Transitions
- **→ Generate CLAUDE.md** (other)
  - Linear advance to Step 10.5.
  - **Citations**: SKILL.md:215-218
  - **Inference?** No

#### Framework Silent On
None.

### Stage 10.5: Generate CLAUDE.md (Host-Project Context Injection)

- **Position**: 11

#### Expected Behavior
This sub-step injects PRD-Taskmaster's discipline into the host project itself. The agent first uses `Glob` to check whether `./CLAUDE.md` already exists; if so it skips. Otherwise it Reads `~/.claude/skills/prd-taskmaster/templates/CLAUDE.md.template` directly (note: SKILL.md explicitly says "`script.py load-template` won't work here — use Read tool"), then exercises judgment to substitute six placeholders (`{{PROJECT_NAME}}`, `{{TECH_STACK}}`, `{{ARCHITECTURE_OVERVIEW}}`, `{{KEY_DEPENDENCIES}}`, `{{TESTING_FRAMEWORK}}`, `{{DEV_ENVIRONMENT}}`, `{{TEST_COMMAND}}`) with discovery-derived values, writes the result to `./CLAUDE.md`, and asks whether the user is on Codex — if yes (and no `codex.md` exists) writes an identical copy. The template embeds a MANDATORY TDD-first workflow ("RED → GREEN → REFACTOR"), a blind-validator agent gate before completion, an Always Do / Never Do block, and parallel-task execution rules.
- **Citations**: SKILL.md:215-225; templates/CLAUDE.md.template:1-636
- **Inference?** No

#### Artifacts
- **`./CLAUDE.md` (TDD-first workflow guide injected into host project root)** (produced)
  - **Citations**: SKILL.md:224; templates/CLAUDE.md.template:1-636
  - **Inference?** No
- **`./codex.md` (optional identical Codex twin)** (produced)
  - **Citations**: SKILL.md:225; README.md:107-119, 238-243
  - **Inference?** No
- **Discovery answers (consumed for placeholder substitution)** (consumed)
  - **Citations**: SKILL.md:221-223
  - **Inference?** No

#### Roles
- **Coding agent (template-fill author and writer)** (agent)
  - **Citations**: SKILL.md:219-224
  - **Inference?** No
- **User (asked whether they use Codex; can preempt by having a pre-existing `CLAUDE.md`)** (human)
  - **Citations**: SKILL.md:217, 225
  - **Inference?** No

#### Transitions
- **→ Choose Next Action** (other)
  - Linear advance to Step 11.
  - **Citations**: SKILL.md:229-235
  - **Inference?** Yes — evidence chain: Step 10.5 has no explicit "proceed to Step N" sentence; Step 11 follows in the SKILL.md numbered spine and is unconditional after host-project context injection.

#### Framework Silent On
None.

### Stage 11: Choose Next Action

- **Position**: 12

#### Expected Behavior
Using `AskUserQuestion`, the agent asks "PRD and tasks ready. How to proceed?" and offers two top-level options: **Show TaskMaster Commands** (default — display command reference, then exit the skill) or **Autonomous Execution** (continue inside the skill). If autonomous is selected the agent asks a follow-up to choose one of four execution modes: **Sequential to Checkpoint** (recommended; tasks one-by-one until next USER-TEST), **Parallel to Checkpoint** (independent tasks in parallel until next USER-TEST), **Full Autonomous** (all tasks parallel, skip user validation), or **Manual Control** (user decides each task). The framework recommends modes by context — Sequential for first-time/critical, Parallel for experienced/non-critical, Full Autonomous for trusted/time-critical, Manual for complex/learning.
- **Citations**: SKILL.md:229-248
- **Inference?** No

#### Artifacts
- **Top-level decision (Handoff vs Autonomous)** (produced)
  - **Citations**: SKILL.md:233-235
  - **Inference?** No
- **Execution-mode selection (one of Sequential / Parallel / Full Autonomous / Manual)** (produced — autonomous branch only)
  - **Citations**: SKILL.md:237-242
  - **Inference?** No

#### Roles
- **Coding agent (poses the question, applies the recommendation heuristic)** (agent)
  - **Citations**: SKILL.md:231, 244-248
  - **Inference?** No
- **User as decision authority on handoff vs autonomous and on execution mode** (human)
  - **Citations**: SKILL.md:233-242
  - **Inference?** No

#### Transitions
- **→ Summary & Start (Handoff branch)** (hand-off)
  - Show TaskMaster Commands path: display command reference, then exit the skill.
  - **Citations**: SKILL.md:234, 252-253
  - **Inference?** No
- **→ Summary & Start (Autonomous branch)** (other)
  - Display same summary plus chosen execution mode, then begin executing under the selected mode's rules.
  - **Citations**: SKILL.md:235, 255
  - **Inference?** No

#### Framework Silent On
None.

### Stage 12: Summary & Start

- **Position**: 13

#### Expected Behavior
The agent emits a summary block (PRD location, task counts, key requirements, validation score, task phases, USER-TEST checkpoints, and TaskMaster command reference). In the Handoff branch this is the terminal action — the skill exits with the user holding a TaskMaster-ready project. In the Autonomous branch the same summary is emitted plus the chosen execution mode, after which the skill begins executing tasks under that mode's rules.
- **Citations**: SKILL.md:251-255
- **Inference?** No

#### Artifacts
- **Summary block (PRD path, counts, requirements, score, phases, checkpoints, commands)** (produced)
  - **Citations**: SKILL.md:253; README.md:259-294 (example output shape)
  - **Inference?** No

#### Roles
- **Coding agent (emits summary; exits or begins execution)** (agent)
  - **Citations**: SKILL.md:251-255
  - **Inference?** No

#### Transitions
- **→ (terminal — Handoff)** (hand-off)
  - Skill exits; the user proceeds with TaskMaster commands themselves outside the skill.
  - **Citations**: SKILL.md:253
  - **Inference?** No
- **→ Execution (Sequential / Parallel / Full Autonomous / Manual)** (other)
  - Autonomous branch begins executing tasks under the selected mode's rules.
  - **Citations**: SKILL.md:255
  - **Inference?** No

#### Framework Silent On
None.

### Stage 13: Execution (Sequential / Parallel / Full Autonomous / Manual)

- **Position**: 14

#### Expected Behavior
A single execution stage with four sub-modes selected at Step 11. **All modes share** five mechanisms: (1) datetime tracking via `track-time.py start|complete <task_id> [subtask_id]`; (2) progress logging via `script.py log-progress` which appends to `.taskmaster/docs/progress.md`; (3) Git policy of branch-per-task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with a `checkpoint-task-NNN` tag; (4) rollback on user command "rollback to task X" via `bash .taskmaster/scripts/rollback.sh X` (creates a backup branch then `git reset --hard` to the checkpoint tag); (5) state tracking via `execution-state.py start|complete|checkpoint <task_id>`. **Sequential to Checkpoint** runs tasks one-by-one — start tracking, create feature branch, for each subtask create sub-branch / implement / test / commit / merge to task branch, complete tracking, log progress, merge to main with checkpoint tag, then stop at next USER-TEST for user validation. **Parallel to Checkpoint** is the same but launches up to 3 concurrent independent tasks and handles merge conflicts automatically. **Full Autonomous** maximizes parallelization (up to 5 concurrent), auto-completes USER-TEST tasks, and only stops when ALL tasks complete. **Manual Control** waits for user commands ("next task", "task {id}", "status", "parallel {id1,id2}").
- **Citations**: SKILL.md:259-292; script.py:633-662 (log-progress); script.py:711-760 (track-time); script.py:762-793 (rollback); script.py:913-992 (execution-state); .taskmaster/scripts/rollback.sh:1-72
- **Inference?** No

#### Artifacts
- **Per-task feature branch `task-{id}-{slug}`** (produced)
  - **Citations**: SKILL.md:265
  - **Inference?** No
- **Per-subtask sub-branch (merged into task branch)** (produced)
  - **Citations**: SKILL.md:265, 274
  - **Inference?** No
- **`checkpoint-task-NNN` Git tag on merged-to-main commit** (produced)
  - **Citations**: SKILL.md:265, 277; script.py:646; .taskmaster/scripts/rollback.sh:13
  - **Inference?** No
- **Time-tracking state `.taskmaster/state/time-tracking.json`** (produced)
  - **Citations**: script.py:717-758
  - **Inference?** No
- **Execution state `.taskmaster/state/execution-state.json`** (produced)
  - **Citations**: script.py:919-987
  - **Inference?** No
- **Progress log `.taskmaster/docs/progress.md`** (produced)
  - **Citations**: script.py:633-662
  - **Inference?** No
- **Rollback backup branch `rollback-backup-<ts>`** (produced — only on user-invoked rollback)
  - **Citations**: .taskmaster/scripts/rollback.sh:39-44; script.py:771-792
  - **Inference?** No
- **Test results / completion evidence per subtask** (produced)
  - **Citations**: SKILL.md:274, 277-278
  - **Inference?** No

#### Roles
- **Coding agent (per-task implementer, runs tracking/state scripts, manages branching)** (agent)
  - **Citations**: SKILL.md:259-292
  - **Inference?** No
- **User (runs USER-TEST checkpoints, can issue "rollback to task X", drives Manual mode)** (human)
  - **Citations**: SKILL.md:266, 278, 292; script.py:553-554 ('Type "passed" to continue to next tasks.')
  - **Inference?** No
- **`script.py log-progress` / `track-time.py` / `execution-state.py` / `rollback.sh` (deterministic mechanics)** (agent — non-LLM tools)
  - **Citations**: script.py:633-662, 711-760, 913-992; .taskmaster/scripts/rollback.sh:1-72
  - **Inference?** No

#### Transitions
- **→ (terminal)** (other)
  - The framework specifies no further stage past task-by-task execution. In Sequential / Parallel modes the run ends when all tasks are complete (with USER-TEST stops along the way). In Full Autonomous it ends when all tasks complete. In Manual it ends when the user stops issuing commands.
  - **Citations**: SKILL.md:269-292
  - **Inference?** No

#### Framework Silent On
None for the four documented mechanics; but see Caveats — there is no specified path from "all tasks merged" to release / deployment / monitoring.

## Stages the Framework Does Not Specify

- **Production deployment / release** — SKILL.md's terminal stages are "Summary & Start" (SKILL.md:251-255) and the four Execution Modes (SKILL.md:259-292); none of the modes specifies a deploy-to-production step. The host-project guide ends at "Mark task complete" and "Commit" (templates/CLAUDE.md.template:514-573); no release step. The comprehensive PRD scaffold's example body shows a "Phase 5: Deployment & Rollout" (templates/taskmaster-prd-comprehensive.md:738-751), but this is filler example content inside the template, not a framework-prescribed stage.
- **Runtime monitoring / observability / on-call** — The five generated runtime utilities (script.py:566-605) are time tracking, rollback, accuracy learning, security audit, and execution state — no observability / alerting / on-call surface. The README's "What You Get" inventory (README.md:188-294) lists PRD, Taskmaster scaffold, CLAUDE.md, and validation report; observability is absent.
- **Incident response in production** — `rollback.sh` is a *git-history* rollback to a `checkpoint-task-NNN` tag with a backup branch (.taskmaster/scripts/rollback.sh:1-72; script.py:762-793); it is invoked on the user phrase "rollback to task X" (SKILL.md:266) and operates on the working tree, not on a deployed system. No production-incident workflow is defined.
- **Product discovery / user research upstream of the feature idea** — The 13 discovery questions begin with "What problem does this solve?" / "Who is the target user?" / "What is the proposed solution?" (SKILL.md:93-98) — i.e., they presume a feature idea is already in hand. The README's pitch is "You have an idea for a feature or product, but..." (README.md:20-26) — the upstream of the idea is not in scope.
- **Multi-stakeholder approval beyond user-as-approver** — The validation-checklist's manual sign-off section names roles (Engineering, Product, Design, QA, Support — reference/validation-checklist.md:259-264) but the SKILL.md flow does not enforce any stakeholder sign-off; the only human authority modeled is "the user" (SKILL.md:66, 159-163, 233-242).
- **Cost / quota / infrastructure provisioning** — Not addressed in SKILL.md or script.py; the only cost-adjacent surface is a SKILL note that an SMS provider's SLA/cost might be a worth-considering open question, embedded as filler example content inside the comprehensive template (templates/taskmaster-prd-comprehensive.md:832-844).
- **Long-term documentation maintenance after handoff** — The framework writes `CLAUDE.md` once at Step 10.5 (SKILL.md:215-225) and `progress.md` is appended on every task completion (script.py:633-662); there is no specified maintenance, refresh, or deprecation path for either artifact post-handoff.
- **Code review beyond the implicit per-task tests + USER-TEST checkpoints** — The CLAUDE.md.template lists "Ready for code review" as a checklist item (templates/CLAUDE.md.template:346) and references blind-validator (templates/CLAUDE.md.template:179-200, 348-371), but neither the SKILL.md 12-step workflow nor the execution-mode rules specify a code-review stage with a reviewer role.
- **PR / merge approval on a remote** — Execution-mode rules describe local git mechanics (branch per task → merge to main with checkpoint tag — SKILL.md:265) but do not specify pull-request creation, remote merge approval, or post-merge cleanup beyond `progress.md` and `checkpoint-task-NNN` tagging.

## Caveats
- Run was local-only; no outbound consents requested. Any external resources referenced (`docs.task-master.dev`, `github.com/eyaltoledano/claude-task-master`, MCP installation packages, `task-master-ai` npm package, the `obra/superpowers-skills`-style external skills, the GitHub releases endpoint hard-coded in `install.sh`) were not fetched and are treated as named references only.
- The four Execution Modes (Sequential / Parallel / Full Autonomous / Manual) are modeled here as a single Stage 13 with four sub-modes rather than four parallel terminal stages, because the framework specifies one shared mechanism block ("All Modes Include" — SKILL.md:259-267) and the four mode descriptions diverge only in concurrency, USER-TEST handling, and turn-taking. Treating them as four separate stages would duplicate the shared mechanism block four times without adding signal.
- Step 10.5 ("Generate CLAUDE.md") is surfaced as its own stage even though SKILL.md numbers it with a `.5` suffix; it writes a substantive artifact (a 636-line TDD-first guide) into the host project that downstream coding agents read on every session, so it deserves stage-level treatment.
- The supplementary structural framework report at `/Users/chadyuk/Dropbox/Code/meta-think/knowledge-base/frameworks/prd-taskmaster.md` was used as orientation; all citations in this report were independently re-grounded in `prd-taskmaster/` source files.
- `SKILL.md.pre-codify` is the pre-refactor version of the skill (a 37 KB earlier draft) and is not modeled as part of the encoded delivery flow; the live spec is `SKILL.md`.
- The dogfooded `.taskmaster/scripts/*` are concrete realized versions of the embedded `_SCRIPT_*` constants in `script.py:711-992` produced by the framework against itself; the canonical bytes that ship to host projects are the `_SCRIPT_*` constants, so citations preferentially target `script.py` line ranges, with `.taskmaster/scripts/rollback.sh` cited where it exposes a user-facing affordance (the "yes/no" confirmation prompt on rollback) that the embedded version of `_SCRIPT_ROLLBACK` in `script.py:762-793` omits — a divergence between the dogfood copy and the embedded version.
- A few Stage transitions (Step 4 → 5, Step 5 → 6, Step 8 → 9, Step 9 → 10, Step 10.5 → 11) are not stated as explicit "proceed to Step N" sentences in SKILL.md and are inferred from the numbered-spine ordering and from each step's documented preconditions; these are flagged as `is_inference: true` in the JSON with evidence chains. The explicit gates the framework does state ("Then proceed to Step 2", "If no PRD found: Proceed to Step 3", "No proceeding without taskmaster detected") are cited as non-inferred.
- The framework's coupling to the external Taskmaster MCP server / CLI means several stages (Init Taskmaster, Parse & Expand Tasks, Insert User Test Tasks, parts of Execution) rely on a tool whose internals are not in this clone; the analysis describes the entry points PRD-Taskmaster calls (`mcp__task-master-ai__initialize_project`, `parse_prd`, `expand_all`, `add_task`) and the parameters it passes, but does not characterize Taskmaster's own behavior beyond what SKILL.md and `reference/taskmaster-integration-guide.md` state about it.
- `templates/taskmaster-prd-comprehensive.md` contains example body content (a worked 2FA case) including a "Phase 5: Deployment & Rollout" section. This is template *example* content rather than a framework-mandated stage; the validator (script.py:255-498) does not check for a deployment section, and SKILL.md never references deployment — it is therefore listed under "Stages the Framework Does Not Specify" rather than as part of the encoded flow.
- The README's older "8-Step Workflow" summary (README.md:357-366) does not match the current SKILL.md 12-step workflow; the live spec is the SKILL.md 12-step structure (codified at v3.0.0), and the README copy appears to be a vestigial earlier description. Citations therefore prefer SKILL.md over the README for stage structure.
