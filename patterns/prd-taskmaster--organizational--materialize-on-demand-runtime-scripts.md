# Pattern: Materialize-on-Demand Runtime Scripts

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 566–598
- **Quote**:
> def cmd_gen_scripts(args: argparse.Namespace) -> None:
>     """Create 5 automation scripts in output directory."""
>     output_dir = Path(args.output_dir)
>     output_dir.mkdir(parents=True, exist_ok=True)
>
>     created = []
>
>     # 1. track-time.py
>     _write_script(output_dir / "track-time.py", _SCRIPT_TRACK_TIME)
>     created.append("track-time.py")
>
>     # 2. rollback.sh
>     _write_script(output_dir / "rollback.sh", _SCRIPT_ROLLBACK)
>     created.append("rollback.sh")
>
>     # 3. learn-accuracy.py
>     _write_script(output_dir / "learn-accuracy.py", _SCRIPT_LEARN_ACCURACY)
>     created.append("learn-accuracy.py")
>
>     # 4. security-audit.py
>     _write_script(output_dir / "security-audit.py", _SCRIPT_SECURITY_AUDIT)
>     created.append("security-audit.py")
>
>     # 5. execution-state.py
>     _write_script(output_dir / "execution-state.py", _SCRIPT_EXECUTION_STATE)
>     created.append("execution-state.py")

### Additional Occurrences
- `prd-taskmaster/script.py` — `_SCRIPT_TRACK_TIME`, `_SCRIPT_ROLLBACK`, `_SCRIPT_LEARN_ACCURACY`, `_SCRIPT_SECURITY_AUDIT`, `_SCRIPT_EXECUTION_STATE` are all defined as triple-quoted Python strings inside `script.py` (~650 lines of embedded scripts).
- `prd-taskmaster/SKILL.md:206–211` — Step 10 mandates `gen-scripts` only after the project has a PRD and task list, never at install time.
- `prd-taskmaster/install.sh` — installer copies SKILL.md, script.py, templates, reference; does NOT copy the 5 runtime scripts. They exist only inside script.py until materialized.
- `prd-taskmaster/.taskmaster/scripts/` — concrete copies of the 5 scripts in the framework's own dogfood directory; per Phase 1 report these may diverge from the embedded versions (the embedded are canonical).

## Pattern Description

The framework defers the creation of its 5 runtime utility scripts (`track-time.py`, `rollback.sh`, `learn-accuracy.py`, `security-audit.py`, `execution-state.py`) until they are needed by a specific project. The scripts are stored as **triple-quoted Python string constants inside `script.py`** (`_SCRIPT_TRACK_TIME`, etc., totaling ~650 lines of embedded code) and only materialized into the host project's `.taskmaster/scripts/` directory at Step 10 of the pipeline.

Three properties differentiate this from a "ship files alongside the skill" pattern:

1. **Single source of truth**: the canonical version of each runtime script lives inside `script.py` as a string. Users cannot modify the canonical version by editing files in their `.taskmaster/scripts/` directory — those are derivatives.
2. **No install-time pollution**: the host's `~/.claude/skills/prd-taskmaster/` directory contains only `SKILL.md`, `script.py`, templates, and reference. The 5 runtime scripts never appear there.
3. **Project-local materialization**: each host project gets its own copy of the 5 scripts (in its `.taskmaster/scripts/`), so projects can independently modify their copies without affecting other projects or the framework.

The pattern composes with the framework's "AI handles judgment, script handles mechanics" principle: the runtime scripts are *more mechanics*, but at execution time. By embedding them in `script.py`, the framework can update them as part of `script.py` updates, propagating fixes uniformly to new projects.

The pattern's signature is **deferred materialization with embedded source**. It contrasts with patterns that ship runtime utilities as separate files in the install directory (which would create a maintenance bifurcation between install-time and runtime versions).

## Underlying Theory

The framework's belief is that runtime scripts have **two consumption profiles** that conflict if served by a single artifact:

- **Pre-project**: the user invokes the skill, which is a Claude Code skill activation. At this point, no project exists yet; the runtime scripts have nothing to track. Shipping them would pollute the install directory.
- **Per-project**: once a project exists, the runtime scripts must be project-local (writing to `.taskmaster/state/` in the project root, not in the install directory). Each project needs its own copy.

The materialize-on-demand pattern resolves this by deferring the per-project copy until Step 10, when the project's `.taskmaster/scripts/` directory exists and the scripts have a meaningful target.

A secondary belief is that **runtime scripts are versioned with `script.py`**: when the framework upgrades, the embedded script strings update; new projects materialized after the upgrade get the new versions. Existing projects can re-run `gen-scripts` to update their copies. The framework does not implement a "diff existing vs. new" check — it overwrites — but the pattern's directionality (canonical → instance) is preserved.

A tertiary belief, visible in the framework's own `.taskmaster/scripts/` directory: the framework dogfoods itself, and its dogfood scripts may drift from the embedded canonical versions. Phase 1 report flags this as a notes-and-caveats item. The pattern's correctness depends on always treating the embedded versions as authoritative.

The contrast with templates (PRD templates, CLAUDE.md template) is informative: templates are *files in the install directory* because they are read by the agent (which has Read tool access). Runtime scripts are *string constants* because they are not read by the agent — they are written to disk as code, and the act of writing is mediated by `_write_script`. The asymmetry reflects the consumption pattern, not arbitrary preference.

## Mechanism

### Structure
1. At install time: `install.sh` copies `script.py` (which contains the 5 string constants) into `~/.claude/skills/prd-taskmaster/`.
2. At Step 10 of the pipeline: agent invokes `script.py gen-scripts --output-dir .taskmaster/scripts`.
3. `cmd_gen_scripts`:
   - Creates the output directory if it doesn't exist.
   - For each of the 5 scripts: `_write_script(output_dir / name, _SCRIPT_<NAME>)`.
   - `_write_script` writes the string content and sets `chmod 0o755` (executable).
4. Returns JSON with the list of created files.
5. Subsequent execution-mode steps reference the materialized scripts (`python3 .taskmaster/scripts/track-time.py start <task_id>`).

### Enforcement
- **Step 10 is mandatory**: every project goes through gen-scripts before execution.
- **Embedded source**: scripts cannot be missing because they are part of `script.py` itself.
- **Executable bit**: `_write_script` sets `0o755` so scripts are runnable without manual `chmod`.
- **Output directory parameterized**: `--output-dir` defaults to `.taskmaster/scripts` but can be overridden — supporting non-standard project layouts.

### Variations
- **Re-materialization**: the pattern does not provide an explicit "update existing scripts" command, but re-running `gen-scripts` overwrites the existing files.
- **Selective materialization**: the framework does not provide a way to materialize a subset (e.g., only `track-time.py`); it's all-or-nothing.
- **Self-hosting**: the framework's own `.taskmaster/scripts/` directory contains an *older* version of these scripts (per Phase 1 report) — evidence that the framework dogfoods itself but the dogfood drift is uncontrolled.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--script-py-available` (expected): the materialization script can be invoked.
- `prd-taskmaster--development-workflow--project-local-state` (expected): runtime scripts must be project-local to track project-local state.
- `prd-taskmaster--agent-capability--shell-can-execute-scripts` (expected): materialized scripts will be invoked via `python3` and `bash`.

### Protected By Interceptions
- Step 10 mandatory ordering — `behavioral-guardrail` against trying to execute before materializing.
- Single-source-of-truth via embedded strings — implicit `failure-mode-countermeasure` against version drift between install-time and runtime copies.

### Composes With Patterns
- `prd-taskmaster--organizational--pipeline-twelve-step` — Step 10 is the materialization slot.
- `prd-taskmaster--organizational--tool-routing-by-determinism` — script.py mechanics include the materialization itself.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — materialized scripts are what populate the accumulation streams.
- `prd-taskmaster--behavioral--context-hygiene-json-marshaling` — deferred loading is the same shape applied at the templates layer.

### Instances Across Frameworks
- **OpenSpec**: schemas are similarly embedded (in code) and materialized on demand into project-local directories.
- **BMAD**: workflow files are loaded on demand from the install directory; less embedding-as-strings.
- **Spec Kit**: ships hook scripts as files alongside the install; does not embed.
- **Claude Code**: harness-level; no analog at this granularity.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition` with a temporal twist: the externalization is *deferred until the project that will host the cognition exists*. The pattern recognizes that "where to put cognition" depends on "what consumes it".

Also serves a **compliance-theory** stance toward `structure-based`: by embedding the canonical script source in code, the framework ensures it cannot be modified out from under itself by users editing the wrong files.

## Economic Attributes
- **Cost Tier**: low — string constants in source vs. separate files; cost difference is trivial.
- **When to Skip**: handoff-only flows (no autonomous execution) technically don't need the materialized scripts, but Step 10 runs unconditionally per the pipeline.
- **Tradeoff**: ~650 lines of embedded code in script.py (making it ~37.7 KB) in exchange for single-source-of-truth, controlled materialization, and no install-time pollution. The cost is paid once at install; the benefit is paid every time a new project is created.
