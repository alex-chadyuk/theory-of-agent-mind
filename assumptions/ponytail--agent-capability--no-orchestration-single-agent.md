# Assumption: A Single In-Context Agent Suffices — No Orchestration Needed

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: implicit-absence
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: docs/agent-portability.md (whole file) + skills/ directory
- **Lines**: docs/agent-portability.md:3-5
- **Quote**:
> Ponytail is an agent-portable skill distribution. The skills in `skills/` hold the core behavior; host-specific files are adapters that make that behavior easy to load in a given agent.

### Supporting Evidence
- **Structural absence**: There is no `agents/` directory, no sub-agent definitions, no planner/worker split, no delegation mechanism anywhere in the framework. The framework report (frameworks/ponytail.md:105, 189-190) confirms: "No multi-agent / persona sub-agent architecture exists. Ponytail is single-agent, in-context constraint injection."
- **File**: frameworks/ponytail.md, Lines 190 — the only place multiple agents appear is the benchmark rig, which "spawns one fresh subagent per task to measure the skill — an evaluation construct, not a runtime architecture."
- The framework's "fan-out" is across *host platforms* (13 adapters), not across agents.

## The Assumption

Ponytail assumes that the entire desired behavior change — forcing minimal solutions — can be achieved by injecting one ruleset into one agent's context. No orchestration, no role-specialized sub-agents, no planner/executor/reviewer split is needed. The reviewing and auditing functions (ponytail-review, ponytail-audit, ponytail-debt) are not sub-agents but one-shot skills the *same* agent invokes. Behavior modification is treated as a context-injection problem, not a coordination problem.

## Why This Is an Assumption

This is an informative absence relative to nearly every other KB framework, which uses multi-agent orchestration (planners, reviewers, specialized personas, delegation). A framework that doubted single-agent sufficiency for this goal might run a dedicated "minimalism reviewer" sub-agent that critiques a builder agent's output, or a planner that pre-decides the ladder rung. Ponytail's bet is that the same agent that writes code can simultaneously hold and apply the constraint — that the constraint is cheap enough to live in-context and does not need a separate enforcing process. This follows directly from the framework's identity as a *constraint*, not a *process*: there is no workflow to orchestrate.

## Implications

- The framework is dramatically lighter-weight than orchestration frameworks: install = inject text, no agent topology.
- The constraint must be self-enforcing within a single context window, which is why the persistence clause ("ACTIVE EVERY RESPONSE") and per-turn/session-start injection exist — there is no external orchestrator to re-impose the rule.
- Review/audit are *self*-review by the same agent reading its own diff, not adversarial review by an independent agent (a weaker check than cross-agent review).
- Portability work goes into adapters (loading the text into 13 hosts) rather than into coordination logic.

## Dependencies and Conflicts

### Depends On
- Host is a strong instruction-follower that can hold and self-apply the constraint
- Per-turn / session-start injection reliably re-anchors the single agent (substitutes for an orchestrator)

### Conflicts With
- Every orchestration-based KB framework's assumption that role separation improves quality
- The implicit claim of independent review (a single agent reviewing its own output shares its blind spots)

### Related Patterns
- Context-injection organizational pattern (one shared builder, no agent topology)
- Single-source-of-truth + thin-copy distribution (fan-out across hosts, not agents)

### Related Interceptions
- The persistence clause substitutes for an external orchestrator re-imposing the rule
- Session-start / per-turn injection re-anchors the single agent each interaction

### Theory Linkage
- Reflects a theory that the dominant agent failure (over-building) is a *bias* correctable in-context, not a *coordination* failure requiring process — hence no orchestration.
