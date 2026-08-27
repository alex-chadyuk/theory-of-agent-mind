# Pattern: Layered Autonomy Boundary

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: economic
- **Pattern Type**: automation-boundaries
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/claude-code.md
- **Lines**: 42-44
- **Quote**:
> The result is a layered prescriptiveness: a hard floor of safety constraints (security monitor, malware analysis reminder, never-skip-hooks) combined with a configurable ceiling of autonomy (auto mode, minimal mode, worktree isolation for batch work).

### Additional Occurrences

**Auto mode changes** (knowledge-base/frameworks/claude-code.md):
> Activated by user choice. Changes execution contract: execute immediately on reasonable assumptions, minimize interruptions, prefer action over planning, do not enter plan mode unsolicited. Retains hard constraints: no data destruction without confirmation, no data exfiltration, no posting to chat platforms without direction.

**Executing with care default adjustability** (system-prompts/system-prompt-executing-actions-with-care.md):
> This default can be changed by user instructions — if explicitly asked to operate more autonomously, then you may proceed without confirmation, but still attend to the risks and consequences when taking actions.

**Minimal mode** (knowledge-base/frameworks/claude-code.md):
> Strips all ambient features: no hooks, no LSP, no plugin sync, no attribution, no auto-memory, no background prefetches, no keychain reads, no CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Skills still resolve.

**Security monitor hard floor** (knowledge-base/frameworks/claude-code.md):
> 1. Hard safety floor (never overridable): Security monitor block rules for prompt injection/scope creep/accidental damage; malware analysis restrictions; never-force-push-main; never-skip-hooks without explicit user request; never-exfiltrate credentials or secrets.

**Scope-matching rule**:
> User instructions can lower the confirmation threshold (auto mode, explicit "operate autonomously") but cannot override the security monitor's hard block rules. Questions are not consent.

## Pattern Description

Claude Code defines automation boundaries as a two-part structure: a non-negotiable hard floor and a user-adjustable ceiling. The hard floor is fixed: security monitor block rules, malware restrictions, git never-rules, no force-push to main, no credentials exfiltration. These cannot be overridden by any instruction, user preference, or mode. The ceiling is adjustable: auto mode lowers the confirmation threshold, minimal mode strips ambient features, CLAUDE.md preauthorizes specific action classes.

The economic implication is that the hard floor defines what the framework considers "non-negotiable quality" — the minimum acceptable behavior regardless of cost. Everything above the floor is configurable based on the user's cost-quality preference: a user who wants fast, autonomous execution trades some confirmation overhead for speed; a user who wants maximum control trades speed for confidence.

Critically, the boundary between the hard floor and the configurable ceiling is explicit and named. Users can increase autonomy; they cannot decrease safety below the floor. Auto mode changes the confirmation threshold for actions that might destroy data but retains "no data destruction without confirmation" as an absolute.

## Underlying Theory

The framework's designers made a specific economic claim: some failures are so costly (credentials leaked, main branch destroyed, malware spread) that no efficiency gain justifies the risk. These failures are treated as having infinite cost, which means no speed/cost tradeoff can make them acceptable.

Above the hard floor, the economic calculation changes: the cost of a false pause (unnecessary confirmation) is real (latency, user friction) and must be weighed against the cost of a false continue (unwanted action). Auto mode makes the explicit judgment that for most actions, the cost of false pauses exceeds the expected cost of false continues. The hard floor identifies the specific exceptions where this judgment is wrong.

The layered structure also reflects a theory about user diversity: different users have different risk tolerances and automation preferences. A developer who wants a "do everything" agent needs auto mode. A programmatic pipeline that needs zero ambient features needs minimal mode. One size cannot fit all use cases; a configurable ceiling with a fixed floor accommodates both.

## Mechanism

### Structure
Hard floor (non-negotiable):
- Security monitor block rules
- Malware analysis restrictions
- Git: never-force-push-main, never-skip-hooks, never-exfiltrate credentials
- No data destruction without confirmation (even in auto mode)
- No data exfiltration
- No posting to chat platforms without direction

Configurable ceiling (user-adjustable):
- **Default mode**: confirm before risky actions; plan mode available; CLAUDE.md context
- **Auto mode**: execute on reasonable assumptions; minimize interruptions; no plan mode unless requested
- **Minimal mode**: strip ambient features; explicit context via CLI flags only
- **CLAUDE.md preauthorization**: class-level preauthorization for specific action types
- **Per-task autonomy instructions**: "operate autonomously" lowers confirmation threshold

### Enforcement
- "Never overridable" language for hard floor rules
- "Retain hard constraints" language in auto mode description — floor persists through ceiling changes
- Security monitor operates independently of mode — it evaluates actions regardless of autonomy level
- "Questions are not consent" — conversational context cannot lower the floor

## Economic Attributes
- **Cost Tier**: variable — hard floor is non-negotiable; ceiling is cost-calibrated to user preference
- **When to Skip**: auto mode or explicit autonomy instructions move the ceiling; nothing moves the floor
- **Tradeoff**: hard floor: user pays confirmation cost for safety-critical actions regardless of efficiency preference; configurable ceiling: user can trade confirmation overhead for speed on non-floor actions

## Cross-References

### Relies On Assumptions
- Some failure modes have costs so high that no efficiency gain justifies the risk (infinite cost failures)
- User risk tolerance is heterogeneous; a fixed confirmation policy cannot serve all users
- The hard floor actions are reliably classifiable (agents can determine what falls below the floor)
- Auto mode's "reasonable assumptions" category is well-defined enough to guide agent judgment

### Protected By Interceptions
- Security monitor as independent evaluator for all autonomous actions
- "Questions are not consent" prevents conversational context from implicitly modifying the floor
- Auto mode retains explicit hard constraints: "no data destruction without confirmation"

### Composes With Patterns
- reversibility-blast-radius-classification (blast-radius classification is how the floor is operationalized)
- scope-matched-escalation (escalation applies above the floor; floor actions are hard-blocked)
- modular-system-prompt-pipeline (autonomy level changes which prompt fragments are active)

### Instances Across Frameworks
- **Spec-Kit**: configurable-automation-boundary uses opt-in/opt-out for test-first and spec-first phases
- **BMAD**: checkpoint-distribution-asymmetry controls when humans are brought in
- Claude Code's explicit hard-floor/configurable-ceiling structure with named non-negotiable rules is the most explicit automation boundary design across analyzed frameworks
