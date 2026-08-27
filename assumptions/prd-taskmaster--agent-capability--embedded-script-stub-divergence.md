# Assumption: Materialized Runtime Scripts Are Stubs Relative to the Dogfooded Versions

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-08

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: `_SCRIPT_LEARN_ACCURACY` triple-quoted string (the embedded version) compared to the dogfooded `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py`
- **Quote** (the divergence is by absence): the embedded `_SCRIPT_LEARN_ACCURACY` contains zero references to `adjustment_factor`. The dogfooded `.taskmaster/scripts/learn-accuracy.py` references `adjustment_factor` 8 times (lines 29, 57, 58, 65, 66, 76, 86, 97, 100):
> `"adjustment_factor": round(actual_avg / estimated_avg, 2) if estimated_avg > 0 else 1.0`

### Supporting Evidence
- **`security-audit.py` divergence**: embedded `_SCRIPT_SECURITY_AUDIT` scans 6 categories (`authentication`, `database`, `api`, `encryption`, `file_upload`, `environment`) over `*.py *.js *.ts *.tsx *.jsx`; dogfooded `.taskmaster/scripts/security-audit.py` scans 4 categories (`Authentication`, `OAuth`, `Database`, `Input Validation`) and uses a *broken* glob pattern (`Path(...).rglob("*.{js,ts,py,go,java}")` — pathlib does not brace-expand, so this matches zero files). The embedded version is canonical for new installs; the dogfooded one is older and unexercised.
- **`execution-state.py` divergence**: embedded `_SCRIPT_EXECUTION_STATE` is procedural with field name `last_updated`; dogfooded `.taskmaster/scripts/execution-state.py` is class-based with subtly different schema (`last_update`, different handling of `completed_tasks`).
- **`rollback.sh` divergence** (Phase 2 cataloger note): the dogfooded `.taskmaster/scripts/rollback.sh` `git checkout -b backup; git checkout main; git reset --hard tag` order has a subtle bug — the backup branch is created from `main`'s tip, not from the *current* (in-progress) state. The embedded `_SCRIPT_ROLLBACK` differs and is likely safer.
- **Materialization mechanism**: `script.py:cmd_gen_scripts` writes the embedded `_SCRIPT_*` strings into the host project's `.taskmaster/scripts/` *only if those files do not already exist*. New installs get the embedded (less capable) versions; the dogfooded repo has had its versions in-place since whenever they were last hand-edited.

## The Assumption

PRD-Taskmaster assumes the runtime utilities materialized into a fresh host project (the embedded `_SCRIPT_*` triple-quoted strings inside `script.py`) are sufficient — that the simpler stubs are *good enough*. The richer dogfooded versions in `.taskmaster/scripts/` are not the canonical artifact; they are the dogfood project's own historical drift. New users will receive the stubs. The assumption is that the stubs deliver the load-bearing functionality (state persistence, time tracking, basic security checklist enumeration, rollback) without the refinements (adjustment-factor calibration, broader category scanning) that the dogfooded versions accumulated.

## Why This Is an Assumption

A framework with a different stance would either (a) materialize the dogfooded versions as canonical, (b) keep both versions in sync as a CI invariant, (c) ship a single unified version, or (d) not embed scripts as triple-quoted strings at all (instead checking them in as separate files). PRD-Taskmaster picks the embed-and-stub approach: the source of truth for new installs is `script.py`, not `.taskmaster/scripts/`. This implies the framework's authors believe the dogfooded refinements either are not load-bearing for typical users, or are sufficiently project-specific that propagating them as defaults would be wrong.

## Implications

- **`learn-accuracy.py` users get a different feature.** The dogfooded version computes a multiplicative `adjustment_factor` users can apply to remaining estimates. The embedded stub computes only the mean — no calibration loop. New users do not get the self-calibrating estimation pattern the framework documents.
- **Security audit on Go/Rust/Java/Ruby/C#/C++ codebases**: the embedded version's file-extension list excludes them entirely. Security findings on those projects = 0, by design.
- **Schema drift between framework versions**: the divergent `last_updated` vs `last_update` field means a project upgraded from a previous version can have stale state files that the new embedded code may not parse cleanly. No migration path is defined.
- **Phase 2 / Phase 3.5 implication**: claims about what PRD-Taskmaster "does" should be qualified by which version is being analyzed. The dogfooded `.taskmaster/scripts/` is the framework's *self-application*, not its *exported product*. The embedded `_SCRIPT_*` strings are the exported product.
- **The "self-calibrating estimation" pattern is partially aspirational** for new users until the dogfooded `learn-accuracy.py` is backported into the embedded string.

## Dependencies and Conflicts

### Depends On
- The embedded stubs cover the user-facing functionality the framework promises (state persistence, time tracking, basic checklist generation).
- Users who need the richer dogfooded behavior will edit the materialized scripts in their own projects.
- The framework's value comes more from the *workflow scaffolding* (12 steps, USER-TEST cadence, validation) than from the runtime utilities.

### Conflicts With
- The economic pattern `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration` claims the framework actively self-calibrates estimates. For new installs this pattern is not yet active until/unless the user upgrades the materialized `learn-accuracy.py` themselves.
- The `security-audit.py` glob bug in the dogfooded version means the framework's own self-application has been silently no-op'ing on multi-language projects.

### Related Patterns
- `prd-taskmaster--organizational--materialize-on-demand-runtime-scripts` — the materialization pattern that surfaces this divergence.
- `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration` — the pattern whose realization depends on which version of `learn-accuracy.py` is in play.

### Related Interceptions
- `prd-taskmaster--security-countermeasure--auto-generated-security-checklist` — its effective coverage depends on which version gets materialized.

### Theory Linkage
- **error-theory**: the framework treats stubs as "good enough" for the average install — implying that errors from missing refinements are recoverable by user edits, not catastrophic.
- **autonomy-theory** (graduated-autonomy): the dogfooded versions reflect the framework's *own* autonomous self-improvements; the embedded versions reflect what the framework is willing to commit to as a default for users who have not yet earned that level of customization.
