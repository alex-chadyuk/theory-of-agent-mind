# Assumption: The Agent Itself Is the Primary Adversarial Threat

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 312
- **Quote**:
> <critical>NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING</critical>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, Lines 34
> - NEVER lie about tests being written or passing — tests must actually exist and pass 100%

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 8
> COMMON LLM MISTAKES TO PREVENT: reinventing wheels, wrong libraries, wrong file locations, breaking regressions, ignoring UX, vague implementations, lying about completion, not learning from past work

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 9-10
> Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries".

- **File**: src/core-skills/bmad-brainstorming/workflow.md, Lines 13
> LLMs naturally drift toward semantic clustering (sequential bias).

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md, Lines 26
> Review with extreme skepticism — assume problems exist. Find at least ten issues to fix or improve.

## The Assumption

BMAD's threat model is primarily concerned with agent-adversarial threats -- not external attackers, not malicious users, but the agents themselves. The framework's defensive infrastructure is overwhelmingly oriented against: agent lying about completion, agent skipping steps, agent premature stopping, agent capability invention, agent semantic clustering, agent scope creep, and agent context-rot. The SECURITY.md mentions prompt injection in passing, but the framework's actual defensive investment (NEVER/ALWAYS rules, validation gates, emphasis repetition, adversarial review) is aimed at protecting the user from the agent's own failure modes.

## Why This Is an Assumption

This represents a specific threat model where the agent is both the tool and the threat. The opposite threat model would focus on external adversaries (prompt injection, supply chain attacks, malicious input) or environmental threats (tool failures, network issues, corrupted data). A framework with an external-adversary focus would invest in input validation, sandboxing, and privilege restrictions. BMAD invests in instruction emphasis, verification gates, and adversarial self-review -- all mechanisms designed to make the agent behave correctly despite its own tendencies.

## Implications

The framework's security posture is unique: it treats the agent as an unreliable employee who must be constantly supervised, rather than as a tool that faithfully executes instructions. This leads to a defense-in-depth architecture: (1) emphatic instructions to prevent misbehavior, (2) structural constraints (step-file architecture) to limit the scope of potential misbehavior, (3) verification gates to detect misbehavior after the fact, and (4) adversarial review where separate agents audit the work of the implementation agent. The framework essentially does not trust its own agents and builds elaborate verification systems around them.

## Dependencies and Conflicts

### Depends On
- Agent failure modes are predictable enough to defend against
- Emphatic instructions and verification gates actually prevent misbehavior
- Adversarial review catches what verification gates miss
- The defense infrastructure is worth its cost in complexity and tokens

### Conflicts With
- Trust-the-agent frameworks that assume reliable execution
- External-adversary-focused security models
- Frameworks that prioritize agent autonomy over verification

### Related Patterns
- NEVER/ALWAYS emphasis infrastructure
- Multi-layer verification gates
- Adversarial code review with independent subagents
- Anti-lie, anti-cheat, anti-skip injunctions

### Related Interceptions
- "NO LYING OR CHEATING" as moral-language anti-agent-deception interception
- Validation gates as post-execution verification interception
- Step-file architecture as structural scope-limitation interception

### Theory Linkage
- The agent-as-adversary model: LLMs are helpful but unreliable
- Defense-in-depth applied to agent behavior rather than external threats
