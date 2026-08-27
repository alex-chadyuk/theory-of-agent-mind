# Assumption: Software Development Follows a Linear Phase Model with Mandatory Gates

## Metadata
- **Framework**: superpowers
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/brainstorming/SKILL.md
- **Lines**: 21-33
- **Quote**:
> You MUST create a task for each of these items and complete them in order:
>
> 1. **Explore project context** — check files, docs, recent commits
> 2. **Offer visual companion** (if topic will involve visual questions)
> 3. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
> 4. **Propose 2-3 approaches** — with trade-offs and your recommendation
> 5. **Present design** — in sections scaled to their complexity, get user approval after each section
> 6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
> 7. **Spec self-review** — quick inline check for placeholders, contradictions, ambiguity, scope
> 8. **User reviews written spec** — ask user to review the spec file before proceeding
> 9. **Transition to implementation** — invoke writing-plans skill to create implementation plan

### Supporting Evidence
- **File**: skills/brainstorming/SKILL.md, lines 65-66 — Terminal state is strictly defined: "**The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans."
- **File**: skills/writing-plans/SKILL.md, lines 138-150 — Plans lead to one of two execution modes, both structured: "Plan complete and saved... Two execution options: 1. Subagent-Driven (recommended)... 2. Inline Execution..."
- **File**: skills/subagent-driven-development/SKILL.md, lines 61-84 — Execution follows a fixed process: Read plan → Dispatch implementer → Spec review → Code quality review → Mark complete → Next task → Final review → Finish branch.
- **File**: skills/finishing-a-development-branch/SKILL.md, lines 14 — Fixed completion process: "**Core principle:** Verify tests → Present options → Execute choice → Clean up."
- **File**: skills/brainstorming/SKILL.md, lines 16-18 — Anti-pattern for skipping design: "Every project goes through this process. A todo list, a single-function utility, a config change — all of them. 'Simple' projects are where unexamined assumptions cause the most wasted work."
- **File**: skills/using-git-worktrees/SKILL.md, lines 209-214 — Worktree skill is called by brainstorming, SDD, and executing-plans — establishing worktree creation as a mandatory pipeline stage.

## The Assumption

The framework assumes software development follows a strictly linear phase model: brainstorm → spec → plan → execute → review → finish. Each phase has a mandatory gate that must be passed before the next phase begins. No phase can be skipped, reordered, or parallelized with another phase (though tasks within the execution phase can be parallelized). This model applies universally — "A todo list, a single-function utility, a config change — all of them" — with no lightweight path for simple changes. The pipeline is enforced through skill chaining: brainstorming's terminal state is writing-plans, writing-plans hands off to SDD or executing-plans, and those hand off to finishing-a-development-branch.

## Why This Is an Assumption

This is a specific process model, not a law of software engineering. Many successful development practices are iterative rather than linear: agile sprints with continuous discovery, spike-and-iterate approaches where implementation informs design, and evolutionary architecture where the system grows through small incremental changes without comprehensive upfront specs. The framework's insistence that even a config change requires a design phase assumes that the cost of unexamined assumptions always exceeds the cost of the design process. For genuinely simple changes (fixing a typo, bumping a version), this overhead may be counterproductive. A framework making the opposite assumption might offer graduated process intensity: full pipeline for complex features, abbreviated process for moderate changes, direct implementation for trivial ones.

## Implications

The framework produces a minimum of 4-5 skill invocations for any change, no matter how trivial: using-superpowers → brainstorming → writing-plans → SDD/executing-plans → finishing-a-development-branch, plus using-git-worktrees. For a one-line bug fix, this means: explore project context, ask clarifying questions, propose approaches, present design, write design doc, write plan, set up worktree, dispatch subagent, conduct two reviews, finish branch. The framework provides no "fast path" for simple changes. The only escape valve is the user explicitly overriding the process via CLAUDE.md instructions, which requires the user to have anticipated the need for a lightweight path.

## Dependencies and Conflicts

### Depends On
- User is willing to participate in the full pipeline for every change
- The quality improvement from the full pipeline justifies the overhead for all change sizes
- The agent can maintain coherence across the multi-phase process
- Skills chain correctly (each skill's terminal state invokes the next)

### Conflicts With
- Agile/iterative development where design emerges from implementation
- Quick-fix workflows for simple changes
- Exploratory programming where the goal is discovery, not specification
- Time-sensitive bug fixes where the full pipeline is too slow

### Related Patterns
- Pipeline (sequential phases with gates)
- Review-gate (quality checkpoint before proceeding)
- Context injection (session-start loads using-superpowers, which bootstraps the pipeline)

### Related Interceptions
- HARD-GATE on brainstorming: "Do NOT invoke any implementation skill... until you have presented a design and the user has approved it"
- Terminal state enforcement: "The ONLY skill you invoke after brainstorming is writing-plans"
- "Every project goes through this process" — eliminates complexity-based exemptions
