# Pattern: Automation Before Verification

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/checkpoints.md
- **Lines**: 5-8
- **Quote**:
> Golden rules:
> 1. If Claude can run it, Claude runs it — Never ask user to execute CLI commands, start servers, or run builds
> 2. Claude sets up the verification environment — Start dev servers, seed databases, configure env vars
> 3. User only does what requires human judgment — Visual checks, UX evaluation, "does this feel right?"

### Additional Occurrences
- **get-shit-done/references/checkpoints.md**, lines 492 — "Never present a checkpoint with broken verification environment."
- **get-shit-done/references/checkpoints.md**, lines 636-650 — Anti-pattern: "BAD: Asking user to start dev server. Why bad: Claude can run `npm run dev`. User should only visit URLs."
- **agents/gsd-executor.md**, lines 222-229 — "Before any `checkpoint:human-verify`, ensure verification environment is ready. Quick reference: Users NEVER run CLI commands."

## Pattern Description

Before presenting any checkpoint for human verification, the agent must automate all preparatory work: start servers, seed databases, configure environment, deploy, run builds. The user should never need to run CLI commands, copy values between services, or set up infrastructure. They should only need to visit URLs, evaluate visual output, and exercise human judgment. If the verification environment isn't ready, the agent must fix it before presenting the checkpoint.

## Underlying Theory

Humans are expensive (in latency and cognitive load). Every CLI command the user runs is a potential error point, a context switch, and wasted time. By maximizing what the agent does before involving the human, the framework concentrates human attention on what only humans can do: visual judgment, UX evaluation, and decision-making. This also prevents "broken checkpoint" scenarios where the user is asked to verify something that doesn't work yet.

## Mechanism

### Structure
1. Execute all auto tasks in the plan
2. Before checkpoint: verify environment is functional (server running, endpoints responding)
3. If environment isn't ready: fix it (deviation Rule 3)
4. Present checkpoint with working verification environment
5. User performs human-only verification (visit URL, evaluate, respond)

### Enforcement
- **Prompt text**: "Users NEVER run CLI commands" throughout executor and checkpoint docs
- **Anti-pattern documentation**: Extensive bad/good examples showing correct pattern
- **Dynamic checkpoints**: Auth gates are the only exception — created when CLI auth fails

### Variations
- **Server lifecycle**: Agent starts server in background, waits for ready signal, keeps running through checkpoints
- **CLI installation**: Auto-install where safe, checkpoint only for user-choice package managers
- **Cross-platform**: Uses `node -e "fetch(...)"` instead of `curl` for Windows compatibility

## Cross-References

### Relies On Assumptions
- CLI tools and APIs can substitute for manual dashboard operations
- The agent can reliably set up and verify environments

### Protected By Interceptions
- Anti-pattern documentation (prevents asking users to run commands)
- Pre-checkpoint environment verification (prevents broken checkpoints)

### Composes With Patterns
- Checkpoint pause protocol (checkpoints are the verification delivery mechanism)
- Deviation rule judgment (Rule 3 fixes blocking issues before checkpoint)

### Instances Across Frameworks
- Unique to GSD. Superpowers doesn't formalize the automation-before-verification contract.
