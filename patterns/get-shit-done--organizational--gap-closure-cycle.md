# Pattern: Gap Closure Cycle

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: commands/gsd/verify-work.md
- **Lines**: 1-10
- **Quote**:
> Validate built features through conversational UAT. One test at a time with persistent state.

### Additional Occurrences
- **commands/gsd/diagnose-issues.md** — Spawns parallel debug agents for UAT gaps.
- **commands/gsd/plan-phase.md** — `--gaps` flag creates gap closure plans.
- **commands/gsd/execute-phase.md** — `--gaps-only` flag executes only gap closure plans.

## Pattern Description

When verification discovers that phase goals aren't fully met, GSD enters a gap closure cycle: verify → diagnose → re-plan → re-execute → re-verify. The verifier identifies specific gaps. Debug agents diagnose root causes. The planner creates targeted gap closure plans (marked with `gap_closure: true` in frontmatter). The executor runs only gap closure plans (`--gaps-only` flag). Then re-verification confirms the gaps are closed. If gaps remain, the user chooses: accept, retry, or stop. This cycle prevents partial implementations from being promoted to the next phase.

## Underlying Theory

First-pass execution rarely achieves 100% of phase goals. Rather than treating verification failure as a dead end, GSD treats it as the start of a focused remediation loop. The cycle is intentionally constrained — after re-verification, the user decides whether to accept remaining gaps rather than entering an infinite fix loop. This reflects a pragmatic balance between completeness and diminishing returns.

## Mechanism

### Structure
1. Verifier identifies gaps in phase goal achievement
2. Debug agents (gsd-debugger) diagnose root causes for each gap
3. UAT.md updated with root causes and proposed fixes
4. Planner creates gap closure plans: `plan-phase --gaps`
5. Executor runs gap plans only: `execute-phase --gaps-only`
6. Re-verification confirms fixes
7. If still gaps: user decides (accept/retry/stop)

### Enforcement
- **Structural**: `--gaps` and `--gaps-only` flags enable targeted remediation
- **User gate**: After re-verification, user chooses next step (not auto-looping)
- **Frontmatter**: Gap closure plans marked in PLAN.md frontmatter for tracking

### Variations
- **Standard**: Full cycle with diagnosis, re-planning, re-execution
- **Direct fix**: User identifies issue and runs `/gsd:fast` for trivial fixes
- **Milestone-level**: `/gsd:plan-milestone-gaps` creates phases for audit-identified gaps

## Cross-References

### Relies On Assumptions
- First-pass execution is insufficient for full goal achievement
- Targeted re-planning is more efficient than re-executing the entire phase
- Users should decide when to stop iterating (not the agent)

### Protected By Interceptions
- User decision gate after re-verification (prevents infinite loops)

### Composes With Patterns
- Goal-backward verification (identifies gaps)
- Plan-check-replan loop (pre-execution quality check for gap plans)
- Wave-based parallel execution (gap plans can run in parallel)

### Instances Across Frameworks
- Superpowers uses "delete and restart" as its recovery pattern rather than targeted gap closure — a more aggressive approach.
