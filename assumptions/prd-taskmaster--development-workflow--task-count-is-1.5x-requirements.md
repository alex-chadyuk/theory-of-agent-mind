# Assumption: Task Count Should Be ceil(Requirements × 1.5), Clamped 10-40

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 501-512
- **Quote**:
> def cmd_calc_tasks(args: argparse.Namespace) -> None:
>     """Calculate recommended task count: requirements * 1.5, clamped 10-40."""
>     raw = math.ceil(args.requirements * 1.5)
>     recommended = max(10, min(40, raw))
>     emit({
>         "ok": True,
>         "requirements_count": args.requirements,
>         "raw_calculation": raw,
>         "recommended": recommended,
>         "formula": "ceil(requirements * 1.5), clamped [10, 40]",
>     })

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 168-180 — `cmd_calc_tasks` is invoked at Step 8 to compute `numTasks` for `mcp__task-master-ai__parse_prd`. The number is the framework's authoritative answer to "how many tasks should this PRD become".
- **File**: prd-taskmaster/reference/taskmaster-integration-guide.md, Lines 244-277 — task-sizing taxonomy (Small 2-4h, Medium 4-8h, Large 8-16h, "Extra Large 16+ should be broken down — taskmaster will struggle").
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 916-955 — worked example: 26 tasks for ~13 functional requirements (close to 1.5x).

## The Assumption

PRD-Taskmaster encodes a precise theory of task granularity: every functional requirement should expand to ~1.5 tasks on average, and total tasks should fall in the 10-40 range. Below 10, the work is too small to merit Taskmaster overhead; above 40, Taskmaster will produce unwieldy task lists. The 1.5 multiplier and the [10, 40] clamp are hardcoded; there is no override flag and no per-PRD adjustment.

## Why This Is an Assumption

The 1.5x ratio and the 10/40 bounds are uncalibrated magic numbers. The framework provides no derivation, no experimental basis, and no adjustment path. A framework that did not encode these would either ask Taskmaster to decide (using its own heuristics), or ask the user, or compute from per-requirement complexity estimates. PRD-Taskmaster's choice produces a consistent task-density across PRDs but enforces it regardless of feature complexity (1 requirement that touches 30 files vs 1 simple CRUD endpoint both expand 1.5x).

## Implications

- A 5-requirement PRD with high per-requirement complexity gets clamped to a 10-task floor — adding "make-work" tasks the framework expects Taskmaster to invent.
- A 30-requirement PRD with simple CRUD gets clamped to a 40-task ceiling — losing granularity.
- The 1.5 ratio implies that ~33% of tasks are "non-requirement" tasks (testing, integration, deployment) added on top of pure-requirement count. This is an architectural opinion about tasks-per-requirement.
- Combined with USER-TEST every-5-tasks, the [10, 40] clamp ensures 2-8 USER-TEST checkpoints per PRD — a usability bound on the human-engagement load.
- Taskmaster receives `numTasks=N` as a hard parameter and is expected to honor it; if Taskmaster generates fewer tasks naturally, this hint may force inflation.

## Dependencies and Conflicts

### Depends On
- Taskmaster honors the `numTasks` parameter as a target (not a strict constraint).
- "Number of REQ-NNN entries" is a meaningful proxy for project complexity.
- The 1.5x ratio reflects real average task-per-requirement density across projects.
- Projects with extreme task density (heavy testing, heavy infrastructure) won't be miscounted by this rule.

### Conflicts With
- Taskmaster's own internal task-generation heuristics if they disagree.
- Frameworks with per-requirement complexity weights (XS/S/M/L/XL).
- Projects where each requirement maps to multiple specialty teams (and thus more tasks).

### Related Patterns
- Pre-PRD discovery → REQ-NNN counting → calc-tasks → Taskmaster `parse_prd` is the artifact-cascade.
- 5-task USER-TEST cadence is calibrated to the 10-40 task range.

### Related Interceptions
- The clamp itself is a thought-interception against PRDs that produce "too few" or "too many" tasks.

### Theory Linkage
- **specification-theory** (formal-translation): tasks are deterministic projections of requirements via a fixed formula, not negotiable based on context.
- **economic / effort-allocation**: the framework allocates the project's task budget by formula rather than by reasoning.
