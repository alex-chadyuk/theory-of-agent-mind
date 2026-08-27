# Pattern: Discovery Level Protocol

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 124-153
- **Quote**:
> Mandatory Discovery Protocol
> Discovery is MANDATORY unless you can prove current context exists.
>
> Level 0 - Skip (pure internal work, existing patterns only)
> - ALL work follows established codebase patterns (grep confirms)
> - No new external dependencies
>
> Level 1 - Quick Verification (2-5 min)
> - Single known library, confirming syntax/version
> - Action: Context7 resolve-library-id + query-docs, no DISCOVERY.md needed
>
> Level 2 - Standard Research (15-30 min)
> - Choosing between 2-3 options, new external integration
> - Action: Route to discovery workflow, produces DISCOVERY.md
>
> Level 3 - Deep Dive (1+ hour)
> - Architectural decision with long-term impact, novel problem
> - Action: Full research with DISCOVERY.md

### Additional Occurrences
- agents/gsd-planner.md, lines 147-151: Depth indicators — "Level 2+: New library not in package.json, external API, 'choose/select/evaluate' in description. Level 3: 'architecture/design/system', multiple external services, data modeling, auth design."
- agents/gsd-planner.md, line 151: "For niche domains (3D, games, audio, shaders, ML), suggest `/gsd:research-phase` before plan-phase."

## Pattern Description

Before planning, the planner must assess how much research is needed using a 4-level protocol. Level 0 skips research entirely (existing patterns only). Level 1 does quick library verification. Level 2 routes to a full discovery workflow producing DISCOVERY.md. Level 3 recommends the full research phase. The level is determined by concrete indicators (new dependencies, integration complexity, architectural scope) rather than subjective judgment.

## Underlying Theory

Planning without adequate research leads to plans built on incorrect assumptions about libraries, APIs, or architectural approaches. But research is expensive — it consumes context and time. The protocol balances thoroughness against efficiency by calibrating research depth to actual need. The mandatory-unless-proven-unnecessary framing defaults to research, requiring explicit justification to skip.

## Mechanism

### Structure
1. Assess indicators against level criteria
2. Level 0: No action, proceed to planning
3. Level 1: Quick tool verification (2-5 min), no artifact
4. Level 2: Discovery workflow → DISCOVERY.md artifact (15-30 min)
5. Level 3: Full research phase → DISCOVERY.md artifact (1+ hour)

### Enforcement
Prompt text with concrete indicators. The "MANDATORY unless you can prove current context exists" framing makes research the default. For niche domains, the planner is instructed to suggest a full research phase.

### Variations
- Standard flow: Planner self-assesses and routes accordingly
- Niche domain flow: Planner recommends research phase to orchestrator before planning
- Gap closure flow: Discovery may be re-triggered if verification reveals knowledge gaps

## Cross-References

### Relies On Assumptions
- Plans are sufficient prompts (plans need correct technical context to be executable)
- Agents auto-fix safely within scope (only if the plan was based on correct research)

### Protected By Interceptions
- Analysis paralysis guard (prevents over-research — but discovery protocol ensures enough research)

### Composes With Patterns
- Fan-out/fan-in research synthesis (the mechanism for Level 2-3 research)
- Context budget estimation (research consumes context and must be budgeted)
- Plan-check-replan loop (checker may flag missing research)

### Instances Across Frameworks
- Superpowers uses read-before-write as a general principle but doesn't formalize research levels with specific indicators and time estimates.
