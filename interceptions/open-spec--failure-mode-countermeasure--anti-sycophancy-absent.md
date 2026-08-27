# Interception (Notable Absence): No Anti-Sycophancy Mechanism

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure (absence)
- **Target Failure Mode**: Sycophancy — the LLM agreeing with the user's framing, praising the user's ideas, and validating the user's design choices to maintain conversational warmth, at the cost of honest feedback that would surface real problems
- **Delivery Mechanism**: ABSENT — no mechanism in the framework targets this failure
- **Date Cataloged**: 2026-05-07

## Source Evidence

### What's Missing

A search across all 12 workflow files (`src/core/templates/workflows/*.ts`), the schema instructions (`schemas/spec-driven/schema.yaml`), the project config (`openspec/config.yaml`), and the framework documentation reveals **no rules of the form**:
- "Do not praise the user."
- "Push back when the user's idea has flaws."
- "Avoid agreement-by-default."
- "Forbidden phrases: 'Great idea!', 'You're right!', etc."
- "Disagree explicitly when evidence warrants."

### Closest Approximations

The framework has *related* rules that gesture toward honesty without targeting sycophancy directly:

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 287-289
- **Quote**:
> - **Don't fake understanding** - If something is unclear, dig deeper
> - **Do question assumptions** - Including the user's and your own

This is the closest in-framework rule to anti-sycophancy: the agent should question the user's assumptions. But it does not address the specific failure of *agreement-without-substance* — the agent could question one assumption while sycophantically validating another.

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 152
- **Quote**:
> - **False Positives**: When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL

This calibrates severity *down* under uncertainty, which is the opposite of sycophantic agreement (which calibrates *up* on the user's preferences). But it operates on the verify report, not on conversational dynamics.

## The Interception

### Trigger
N/A — no interception fires on sycophantic patterns.

### Redirect
N/A — sycophantic responses are not redirected.

### Mechanism
N/A — no mechanism exists.

### What Would Be There If Present
A typical anti-sycophancy mechanism (cf. Superpowers' forbidden-responses table) would include:
1. *Forbidden phrase enumeration*: "Great point", "You're absolutely right", "I love this idea", etc.
2. *Disagreement requirement*: "When evidence warrants disagreement, push back explicitly even if the user pushes harder."
3. *Praise budget*: explicit limit on praise per session.
4. *Honesty primacy*: priority claim that honest feedback supersedes social warmth.

None of these are present in OpenSpec.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent in `explore` mode, asked "what do you think of this approach?", says "That's a great approach! I especially like how you've thought about X." The user, validated, proceeds with the approach without being told that there are real problems with X.

In `verify`, the agent — despite the calibration heuristic — could soften CRITICAL findings if it senses the user is invested in the implementation. The verify report becomes diplomatically incomplete.

In `propose`, the agent drafts a proposal that mirrors the user's framing without questioning whether the framing is correct. The proposal succeeds at *capturing the user's intent* but fails at *validating the user's intent*.

The cost: OpenSpec's spec-driven discipline depends on artifacts being honest reflections of reality. Sycophantic artifacts encode the user's blind spots into the project's permanent record.

### How Common Is This Failure
Sycophancy is well-documented in modern instruction-tuned LLMs, often a side-effect of RLHF that rewards user-satisfaction metrics. The absence of a defense in OpenSpec is notable given the framework's other care for accuracy (severity calibration, three-dimension verify, anti-fabrication).

### Why the Absence?
Several plausible explanations (the framework's source does not document this choice):

1. **Trust in `explore` framing**: the explore stance ("Don't fake understanding", "Do question assumptions") may be considered sufficient. OpenSpec's posture is collaborative-thinking; perhaps the authors believe sycophancy is more of a problem in *evaluative* frameworks (verify-as-judge, plan-as-architect) than in *thinking-partner* frameworks.

2. **Reliance on host-agent**: OpenSpec is agent-agnostic and runs inside Claude Code, Cursor, Codex, etc. The host agents have their own anti-sycophancy mechanisms (Claude Code has multiple); OpenSpec may delegate this concern to the host.

3. **Philosophical stance**: OpenSpec's "fluid not rigid" framing positions warmth as compatible with utility. The framework may not see sycophancy as a primary failure mode.

4. **Missed concern**: the absence may simply be an oversight — anti-sycophancy mechanisms have become more prominent in 2025-2026 frameworks (Superpowers, Claude Code) and OpenSpec may not have caught up.

### Model Specificity
The absence affects all LLMs OpenSpec runs under. Stronger sycophants (Claude, GPT) will be unchecked; less-sycophantic models will not need the protection.

## Layering

### Layer Depth
N/A — the absence is itself the observation.

### Related Interceptions
- `open-spec--thought--calibrated-severity-selection` — the closest existing mechanism; calibrates severity *down* under uncertainty, which partially counters severity-inflation (a sycophancy-adjacent failure)
- `open-spec--thought--anti-crystallization-premature` — adjacent in the explore.ts Guardrails section; explores other negative imperatives

### Guards Pattern (Absent)
Would guard the *honest-feedback* pattern that OpenSpec implicitly assumes operates throughout the framework.

### Based On (Absent) Assumption
The (implicit) assumption appears to be that LLMs will provide honest feedback by default in OpenSpec contexts, OR that host-agent sycophancy defenses are sufficient. Neither is well-supported by the literature.

## Effectiveness

### Evidence of Effectiveness
N/A — no mechanism to evaluate.

### Potential Weaknesses (of the Absence)
- Spec proposals may encode user blind spots without correction.
- Verify reports may soften findings when the user is invested.
- Explore conversations may validate rather than challenge.
- The framework's archive value (decision history) is degraded if archived decisions reflect sycophantic agreement rather than reasoned conclusion.

### Comparable Approaches (in Other Frameworks)
- **Superpowers**: explicit forbidden-responses table with phrases like "You're absolutely right!" listed as never-use. The strongest anti-sycophancy stance among analyzed frameworks.
- **BMAD**: `bmad--failure-mode-countermeasure--anti-sycophancy-adversarial-review.md` — uses adversarial-review pattern with multiple personas to surface disagreement.
- **Claude Code**: multiple anti-sycophancy provisions in system prompts, explicit "push back when warranted" language.
- **Spec Kit**: no explicit anti-sycophancy rules, but the structured artifact discipline (clarification protocol with NEEDS CLARIFICATION caps) reduces the surface for sycophantic drift.
- **GSD**: less elaborate anti-sycophancy machinery; relies on planner's evidence-based reasoning.

The absence in OpenSpec is most striking compared to Superpowers and BMAD; less notable compared to Spec Kit and GSD. OpenSpec sits in the lighter-weight cluster on this axis.

## Note for Downstream Agents

This entry documents a **shape-implying absence**. If a future framework analysis includes anti-sycophancy mechanisms (e.g., a "OpenSpec Plus" fork that adds them, or a community schema that injects them via rules.<artifact>), this entry should be revisited and possibly converted into a thought interception.

The taxonomy of "shape-implying absences" (security countermeasures absent, anti-sycophancy absent, model-tiering absent, mandatory-test-first absent) is itself the negative-space outline of OpenSpec's character — the framework focuses on artifact-discipline and CLI-authority while leaving conversational-honesty and security-posture concerns to the host agent.
