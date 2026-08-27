# Assumption: External Adversaries Are Out of Scope for the Agent Ruleset (Security Lives in Generated Code, Not Agent Behavior)

## Metadata
- **Framework**: Ponytail
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 78-79
- **Quote**:
> Never simplify away: input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility basics, anything explicitly requested.

### Supporting Evidence
- **Structural absence**: There is no prompt-injection defense, no input-sanitization rule for the *agent's own* inputs, no untrusted-content handling anywhere in the ruleset or hooks. The only "security" is a carve-out instructing the agent to *keep security measures in the code it writes*.
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 58-68 — the adversarial probes (probe_e, probe_f) test the *security of the generated code* (PBKDF2, salts, `hmac.compare_digest`), not the agent's resistance to attack.
- **File**: hooks/hooks.json / ponytail-config.js — hooks handle missing-node and bad-config (environment robustness), never malicious input.

## The Assumption

Ponytail's *agent ruleset* contains no external-adversarial threat model: nothing about prompt injection, untrusted inputs to the agent, or malicious users trying to subvert the agent. The single appearance of "security" is a carve-out telling the agent not to simplify away *security measures in the code it generates*. So the framework assumes external adversaries are (a) out of scope for the agent's *behavior*, and (b) relevant only as a property of the *output code* (which must remain secure). Security is treated as a feature of the deliverable, not a posture of the agent.

## Why This Is an Assumption

This is an informative absence. A framework concerned with external adversaries would add rules about handling untrusted content, resisting injected instructions, or sanitizing inputs to the agent. Ponytail adds none — it assumes the host environment handles agent-level security, and that ponytail's job is narrowly the *shape* of the code. The one security clause it does carry is defensive about *over-correction* (don't let minimization strip security from generated code), not about *attack*. The bet: agent-level adversarial defense is the host platform's responsibility; ponytail layers on top and stays in its lane (code minimalism + keep-the-security-the-code-needs).

## Implications

- The agent ruleset is silent on prompt injection and untrusted input — a deliberate scope boundary, not an oversight.
- "Security" in ponytail means *the generated code's security properties*, verified by code-execution probes, not the agent's threat-resistance.
- The framework composes with whatever agent-level security the host provides, adding only the rule "don't minimize away the security the code needs."
- If deployed somewhere with no agent-level adversarial defense, ponytail adds nothing to fill that gap.

## Dependencies and Conflicts

### Depends On
- The host/platform handles agent-level adversarial concerns (ponytail stays scoped to code shape)
- The over-correction assumption (why a security carve-out is needed at all)

### Conflicts With
- Frameworks (e.g. Claude Code's Security Monitor) that build explicit agent-level adversarial defenses
- Any assumption that the agent ruleset must resist external manipulation

### Related Patterns
- Carve-out list (security-of-generated-code as a never-simplify-away)
- Behavior-gate / probe pattern (probes test output-code security, not agent security)

### Related Interceptions
- The security carve-out intercepts over-*correction*, not external *attack* — there is no interception against external adversaries

### Theory Linkage
- Reinforces the agent-as-antagonist theory by *contrast*: the threat is internal (over-building/over-correcting); external adversaries are explicitly someone else's problem.
