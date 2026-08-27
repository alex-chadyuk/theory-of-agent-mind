# Assumption: The User Will Actively Validate at USER-TEST Checkpoints

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 532-554
- **Quote**:
> "template": (
>     f"# USER-TEST-{checkpoint_num}: User Validation Checkpoint {checkpoint_num}\n\n"
>     f"## Purpose\n"
>     f"Manual testing of functionality implemented in Tasks {start}-{end}\n\n"
>     f"## Prerequisites\n"
>     f"All subtasks in Tasks {start}-{end} must be completed and merged to main branch.\n\n"
>     f"## Testing Checklist\n\n"
>     f"### Functionality Tests\n"
>     f"- [ ] Test each requirement covered in Tasks {start}-{end}\n\n"
>     f"### Integration Tests\n"
>     f"- [ ] Test integration between components\n"
>     f"- [ ] Verify no regressions in existing features\n\n"
>     f"## Acceptance Criteria\n"
>     f"- All functionality tests pass\n"
>     f"- No critical bugs found\n"
>     f"- Performance meets targets\n\n"
>     f"## If Tests Fail\n"
>     f"1. Document issue in .taskmaster/docs/progress.md\n"
>     f"2. Create fix tasks before proceeding\n"
>     f"3. Do NOT continue to next tasks until fixed\n\n"
>     f"## When Complete\n"
>     f'Type "passed" to continue to next tasks.'
> ),

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 38, 277-278 — "User Testing Checkpoints: Every 5 tasks" / "Stop at next USER-TEST for user validation".
- **File**: prd-taskmaster/SKILL.md, Lines 300 — "USER-TEST checkpoints catch issues early".
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1242-1247 — "WHEN COMPLETE: Stop and report ... USER-TEST-{N} - User validation required".

## The Assumption

PRD-Taskmaster assumes the user (a) is present and reachable when each USER-TEST checkpoint fires, (b) will actually run "Manual testing of functionality from Tasks {start} to {end}" rather than rubber-stamping with "passed", (c) will document failures in `progress.md` and create fix tasks before continuing, and (d) understands "Verify no regressions in existing features" enough to actually do regression testing. The cadence of every 5 tasks IS the framework's bet that this level of human engagement is sustainable.

## Why This Is an Assumption

A framework that did not make this assumption would either provide automated regression tests at the checkpoint (running a real test suite and gating on results), or treat USER-TEST as advisory only ("recommend manual testing"). PRD-Taskmaster goes the opposite way: it makes USER-TEST a hard gate (the agent stops until the user types "passed") but offers no automation that would let a bored user maintain quality without engagement. The risk is that the gate becomes a rubber stamp.

## Implications

- USER-TEST is the framework's strongest defense against silent-skip cascades and accumulated drift — and that defense is entirely on the user's shoulders.
- The provided template is generic boilerplate ("Test each requirement covered in Tasks {start}-{end}") — the user must do real validation work; the framework only schedules and checklists the gate.
- A user who types "passed" to every checkpoint to keep moving fast collapses the entire defense layer. The framework cannot detect this rubber-stamping.
- "Full Autonomous" mode auto-completes USER-TESTs (SKILL.md:287) — explicitly disabling this assumption while warning about it.
- Combined with the assumption that the user is a technical engineer (see `prd-taskmaster--user-interaction--user-is-technical-engineer-author.md`), this is a high-engagement model — comparable to BMAD's halt-at-menus pattern in expected-user-effort, though PRD-Taskmaster only halts every 5 tasks instead of every step.

## Dependencies and Conflicts

### Depends On
- User is present, attentive, and willing to do manual validation every 5 tasks.
- User understands what regression testing looks like for THIS project.
- User won't rubber-stamp gates to keep moving fast.
- "Type 'passed' to continue" is interpreted as a literal commitment, not a UX nuisance.

### Conflicts With
- Headless / overnight runs where no human is available.
- Automated-CI-only verification frameworks.
- Threat models that anticipate user fatigue / rubber-stamping (the framework lacks defense against this).

### Related Patterns
- USER-TEST as `organizational/review-gate`.
- Progress.md as `behavioral/recovery` artifact (the user logs failures here).
- 4-mode autonomy ladder where Full Autonomous explicitly bypasses this assumption.

### Related Interceptions
- "Type 'passed' to continue" — user-action-as-gate.
- "If Tests Fail: ... Do NOT continue to next tasks until fixed" — cascade-stopper directed at the human.

### Theory Linkage
- **autonomy-theory** (graduated-autonomy): the user is the trusted oversight layer at every 5-task boundary; the agent is autonomous within those windows.
- **quality-theory** (process-correct + outcome-correct hybrid at this gate): USER-TEST is the one place where the framework acknowledges outcome quality must be checked, but it delegates the check to the human.
