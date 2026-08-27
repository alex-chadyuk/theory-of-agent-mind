# Pattern: Checkpoint Distribution Asymmetry

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 22-29
- **Quote**:
> ### CHECKPOINT 1
>
> Present summary. If token count exceeded 1600 and user chose [K], include the token count and explain why it may be a problem. HALT and ask human: `[A] Approve` | `[E] Edit`
>
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked — only the human can change it. Display the finalized spec path to the user as a CWD-relative path (no leading `/`) so it is clickable in the terminal. → Step 3.
> - **E**: Apply changes, then return to CHECKPOINT 1.

### Additional Occurrences

**Planning-phase checkpoints (high density):**
- src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 45-52: HALT for intent clarification, HALT for multi-goal split decision, HALT for re-asking missed questions
- src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 19-20: "If intent gaps exist, do not fantasize, do not leave open questions, HALT and ask the human."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 20-23: Token count exceeds 1600 → HALT for split-or-keep decision
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 56-57: CHECKPOINT before review: "Present a summary before proceeding: diff stats, review_mode, and loaded spec/context docs. HALT and wait for user confirmation."
- src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-06-final-assessment.md: Final assessment produces READY/NEEDS WORK/NOT READY decision

**Implementation-phase checkpoints (low density):**
- src/bmm-skills/4-implementation/bmad-dev-story/workflow.md: Only 3 HALT conditions across the entire implementation workflow: new dependencies, 3 consecutive failures, missing configuration
- src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md: No checkpoints — "Hand {spec_file} to a sub-agent/task and let it implement."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md: No implementation checkpoints — implement directly, review afterward

**Review-phase checkpoints (mixed):**
- src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 40-42: Spec loop iteration cap: "If it exceeds 5, HALT and escalate to the human"
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 17-18: HALT when subagents unavailable — "generate prompt files and HALT. Ask the user to run each in a separate session."

## Pattern Description

BMAD distributes human-approval checkpoints unevenly across its workflow phases. Planning phases are checkpoint-dense: intent clarification requires human input, scope decisions require approval, spec approval is a formal gate with frozen-after-approval semantics, and token overruns trigger split-or-keep decisions. Implementation phases are checkpoint-sparse: the dev-story workflow has only three narrow HALT conditions (none of which are planned checkpoints — they are all exception-triggered circuit breakers), and Quick Dev's implementation step has zero checkpoints.

This creates a distinctive pattern: many decision points before code is written, almost none while code is being written, then moderate oversight during review. The framework front-loads human judgment into planning decisions and delegates execution to the agent with minimal interruption.

## Underlying Theory

Human judgment is most valuable when decisions are irreversible or high-leverage. Planning decisions (what to build, how to scope it, what the acceptance criteria are) are high-leverage because they constrain all downstream work. Implementation decisions (which variable name, which loop construct, how to organize helper functions) are low-leverage because they can be revised during review. By concentrating checkpoints where decisions matter most, the framework optimizes the human's time — they are consulted when their input changes the outcome and left out when it would not.

The frozen-after-approval semantics for approved specs operationalize this theory: once the human has approved the plan, only the human can change it. The agent's autonomy during implementation is bounded by the approved plan, not by ongoing human supervision.

## Mechanism

### Structure
Checkpoint density by phase:
1. **Intent/Scope** (Quick Dev Step 1): 3+ potential HALTs (clarification, multi-goal, re-ask)
2. **Planning** (Quick Dev Step 2): 2+ potential HALTs (intent gaps, token overrun, spec approval)
3. **Implementation** (Quick Dev Step 3, Dev Story): 0 planned checkpoints, 3 exception HALTs
4. **Review** (Quick Dev Step 4, Code Review): 1-2 potential HALTs (subagent unavailable, spec loop cap)
5. **Readiness** (Phase 3): 1 major gate (READY/NEEDS WORK/NOT READY)

### Enforcement
- Planning checkpoints use explicit "HALT and ask human" instructions with enumerated options ([A]/[E], [S]/[K])
- Frozen-after-approval semantics prevent agent from modifying approved decisions
- Implementation HALT conditions are exception-based: they trigger only when something goes wrong, not at planned intervals
- Spec loop cap (5 iterations) prevents infinite review-fix cycles

### Variations
- **Full lifecycle**: Additional checkpoints at PRD creation (12-step interactive workflow), architecture creation, epic creation, and story creation — all planning-heavy
- **Quick Flow**: Compressed but same pattern — checkpoints in steps 1-2, free execution in step 3, oversight in step 4
- **One-shot**: Minimal checkpoints — implement directly, review afterward, present for approval
- **Dev Story**: Extreme version — entire multi-task implementation runs without any planned checkpoints

## Cross-References

### Relies On Assumptions
- Human judgment is most valuable for irreversible/high-leverage decisions
- Implementation decisions are low-leverage relative to planning decisions
- Well-validated plans make implementation decisions mechanical
- Exception-based HALTs are sufficient to catch genuine implementation problems

### Protected By Interceptions
- Frozen-after-approval semantics (agent cannot modify approved plan)
- HALT conditions as circuit breakers (catch implementation exceptions)
- Spec loop cap (prevents infinite loopback between review and implementation)

### Composes With Patterns
- Continuous execution between checkpoints (the implementation-side consequence of sparse checkpoints)
- Asymmetric validation rigor (heavy planning validation enables light implementation oversight)
- Quick Flow bypass (preserves the checkpoint asymmetry even in compressed form)

### Instances Across Frameworks
- **Superpowers**: Distributes checkpoints more evenly. The announce-before-act and verify-before-claim patterns create ongoing checkpoints during implementation, not just during planning. Superpowers does not trust the agent to execute extended automation runs without verification.
- **Get-Shit-Done**: GSD's checkpoint-pause protocol creates natural pause points between tasks (but not within them). GSD also has the plan-check-replan loop, which is a planning checkpoint pattern similar to BMAD's. However, GSD's context budget estimation naturally limits the length of any automation run (2-3 tasks per plan, ~50% context budget), while BMAD's dev-story can run through an entire story's tasks in one session. The key difference: GSD fragments work into small units with natural boundaries; BMAD allows large continuous runs with exception-only interrupts.

### Theory Linkage
This pattern applies the principle of "optimize for the bottleneck" from theory of constraints. The human is the bottleneck in agentic development — their attention is scarce and expensive. By concentrating checkpoints where human judgment has maximum leverage (planning) and minimizing them where human input adds minimal value (implementation), the framework optimizes the throughput of the human-agent system as a whole.

## Economic Attributes
- **Cost Tier**: low (human time is allocated efficiently — few interruptions during implementation)
- **When to Skip**: When the human wants to observe implementation in real-time (learning context), when the agent is implementing in an unfamiliar domain, or when the story spec is known to be incomplete.
- **Tradeoff**: Sparse implementation checkpoints maximize agent throughput and minimize human context-switching, but sacrifice the human's ability to course-correct during implementation. If the plan was flawed in ways not caught by validation, the entire implementation must be completed and reviewed before the flaw surfaces. The framework accepts this risk because it believes its heavy planning validation catches plan-level flaws, and the three-layer adversarial review catches implementation-level flaws.
