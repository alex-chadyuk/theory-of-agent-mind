# Assumption: A Closed Catalogue of 9 Failure Modes Covers Orchestrator Reality

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/orchestrator-failure-patterns.yaml`
- **Lines**: 19-58 (full catalogue)
- **Quote** (header comment + 9 entries):
> # IMPORTANT: keys must be exactly `mode`, `budget`, `escalateImmediately`, `description`. Unknown keys are a hard validation failure (Q9 strict).
> version: v1
> patterns:
>   - mode: SecretScanBlocked
>   - mode: PushRaceWithMergeQueue
>   - mode: RebaseConflict
>   - mode: VerificationFailure
>   - mode: ReviewerMajorOrCritical
>   - mode: EnvHookFailure
>   - mode: AttestationVerifyMismatch
>   - mode: LongRunningPRBlocksWorker
>   - mode: StackedPRBaseSquashed

### Supporting Evidence
- Each entry has a `budget` (retry cap) and `escalateImmediately` flag.
- **File**: `.ai-sdlc/schemas/orchestrator-failure-patterns.v1.schema.json` — schema-validated at orchestrator startup (refuses to start on violation).

- **File**: framework report — RFC-0015 §13 Q9
> Per-mode `budget` is the retry cap before escalation. Setting `budget: 0` OR `escalateImmediately: true` skips the remediation loop and goes straight to `needs-human-attention`.

## The Assumption

AI-SDLC assumes the universe of orchestrator failure modes is *enumerable* — that 9 named patterns cover the actually-occurring failure space well enough to drive automated remediation. Each pattern has a specific signature ("git push rejected with `push declined due to repository rule violations` + `Secret Scanning` mention"), a retry budget, and a remediation step. New failure modes require updating the YAML and the schema validates at startup.

## Why This Is an Assumption

The alternative is open-ended exception handling — every failure routes to "unknown error, escalate." AI-SDLC commits to a closed catalogue and stakes the orchestrator's startup behaviour on schema conformance ("schema-violation = orchestrator refuses to start"). This bets that (a) the 9 modes capture ≥90% of in-the-wild failures, (b) the remediation steps are specific enough to actually work, (c) the catalogue can evolve cleanly as new modes surface. The framework operationalises the bet: each pattern has a typed handler in `pipeline-cli/src/orchestrator/playbook/handlers/`, a budget, and an escalation policy.

## Implications

- `pipeline-cli/src/orchestrator/playbook/handlers/` ships one TypeScript handler per pattern (e.g., `rebase-conflict.ts`, `verification-failure.ts`).
- The orchestrator state machine (`pipeline-cli/src/orchestrator/playbook/state-machine.ts`) routes failures through the catalogue.
- Unknown failures fall through to `needs-human-attention` — the framework's escape hatch when no pattern matches.
- The catalogue version (`version: v1`) signals that the framework expects to evolve the schema; adopter override via YAML is supported but constrained by the same schema.
- The strict-keys policy ("Unknown keys are a hard validation failure (Q9 strict)") prevents drift between the YAML and the typed handlers.

## Dependencies and Conflicts

### Depends On
- The 9 patterns being a reasonable model of in-the-wild orchestrator failures.
- Handlers being correctly implemented (a bug in `rebase-conflict.ts` cascades to every rebase-conflict event).
- New failure modes being added to the YAML faster than they break adopter pipelines.

### Conflicts With
- Open-ended retry-with-backoff designs that don't classify failures by type.
- Frameworks that treat failure-mode enumeration as a leaky abstraction.

### Related Patterns
- Failure-pattern-state-machine pattern.
- Budget-bounded-retry pattern (each pattern has an integer budget).
- Schema-validated-on-startup pattern (the orchestrator refuses to run on bad config).

### Related Interceptions
- Each pattern is itself a structural interception against a specific failure class.
- `escalateImmediately: true` is the interception for failures whose remediation is "always escalate, never retry" (none of the 9 default patterns use it, but the field exists).

### Theory Linkage
Linked to the **threat-model** (cascade-model): cascades are bounded by per-pattern budgets, never unbounded retry. Linked to the **error theory**: the framework's error model is a closed taxonomy with typed handlers — explicit failure categorisation, not generic exception handling.
