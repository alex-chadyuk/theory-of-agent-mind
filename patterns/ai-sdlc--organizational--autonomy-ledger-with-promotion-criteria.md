# Pattern: Autonomy Ledger with Promotion/Demotion Criteria

## Metadata
- **Framework**: AI-SDLC (RFC-0008)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: advisory (promotion criteria); mandatory (ledger records)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: .ai-sdlc/autonomy-policy.yaml (described in framework report)
- **Lines**: framework report `ai-sdlc.md` line 270
- **Quote**:
> | `.ai-sdlc/autonomy-policy.yaml` | `AutonomyPolicy` resource: levels 0 (Observer) and 1 (Junior); promotion criteria (`approval-rate ≥ 0.95`, `test-pass-rate ≥ 1.0`); demotion triggers (failed-test → demote-to-0 7d; security-finding → demote-to-0 30d). |

### Additional Occurrences

**Schema** (`spec/schemas/autonomy-policy.schema.json`): the canonical schema for the AutonomyPolicy resource.

**SA scoring system** (`orchestrator/src/sa-scoring/`, RFC-0008): admission composite scoring with three layers (deterministic, structural, LLM). Includes:
- `did-compiler` — design intent document compiler
- `drift-monitor` — calibration drift detection
- `exemplar-bank` — labeled examples for calibration
- `feedback-store` — agent-feedback persistence
- `rescore-orchestrator` — re-evaluate scores when calibration changes

**Calibration log** (`pipeline-cli/src/dor/calibration-log.ts`): records every DoR decision with verdict, confidence, and gate-level findings. The log is the corpus for promotion calibration.

**Corpus aggregators** (multiple): `cli-sa-calibrate`, `cli-sa-feedback`, `dor-corpus`, `orchestrator-corpus`, `deps-corpus`, `tui-corpus`. Each rolls up a slice of operator/agent activity for promotion decisions.

**Promotion runbooks**: `docs/operations/orchestrator-promotion.md`, `docs/operations/deps-composition-promotion.md`. Each documents the hybrid promotion path (corpus evidence OR operator spot-check) to flip a feature flag from experimental to default-on.

## Pattern Description

The framework maintains a **persistent record of agent performance** and uses that record to make graduated-autonomy decisions. Three composing structures:

1. **Autonomy ladder**: levels 0 (Observer — agent dispatches but operator approves every PR), 1 (Junior — agent dispatches with selective oversight), with promotion/demotion criteria
2. **Performance metrics**: `approval-rate ≥ 0.95` and `test-pass-rate = 1.0` over a window (10 tasks) trigger promotion
3. **Demotion triggers**: failed-test event → demote to 0 with 7-day cooldown; security-finding → demote to 0 with 30-day cooldown

The system is the operationalisation of "graduated autonomy" — the agent's autonomy level is not static; it's a learned policy that responds to evidence.

Adjacent knowledge-accumulation surfaces in the framework:

| Corpus | Aggregates | Used for |
|--------|-----------|----------|
| Calibration log | DoR decisions (Stage A/B verdicts) | Stage A rule tuning, Stage B model calibration |
| `dor-corpus` | Across many issues | Promoting DoR features from experimental → default-on |
| `orchestrator-corpus` | Across many ticks | Promoting orchestrator phases |
| `deps-corpus` | Across many dispatches | Promoting deps composition layer |
| `sa-exemplar` (schema) | Labeled admission decisions | SA scoring calibration |
| `feedback-store` | Operator-tagged disagreements | Calibration adjustment |
| Pattern detection telemetry | Tool call sequences in `~/.claude/usage-data/tool-sequences.jsonl` | `/detect-patterns` proposes new commands/hooks |

All of these compose: each agent dispatch produces traces; traces accumulate in corpora; corpora drive promotion / demotion / calibration / proposed automation.

## Underlying Theory

The framework's belief: **agent autonomy should be earned, not granted; and the evidence for earning it lives in persistent, auditable records of past behaviour.** Three motivating concerns:

1. **Calibration over assertion**: an agent's claim "I am ready for level 1" is not auditable. A 0.95 approval-rate over 10 tasks *is*. The framework prefers metrics to claims.

2. **Bidirectional movement**: the autonomy ladder is bidirectional — agents demote on security findings (30-day cooldown) or failed tests (7-day cooldown). This is the cost of an autonomy bug: the system loses trust and must re-earn it.

3. **Corpus-driven promotion**: feature flags (`AI_SDLC_AUTONOMOUS_ORCHESTRATOR`, `AI_SDLC_DEPS_COMPOSITION`) are promoted from `experimental` to default-on only when the corpus aggregator + operator spot-check support it. The framework's *own* features are subject to the same promotion discipline as agent autonomy.

The autonomy ledger reflects the framework's **"operator as decision steward"** thesis from `VISION.md` — the operator's job is to certify the agent for graduated autonomy, not to review every commit.

## Mechanism

### Structure

```
Per-agent autonomy state (autonomy-policy.yaml):
  level: 0 (Observer) | 1 (Junior) | ... | 5
  promotionCriteria:
    approvalRate: ≥0.95
    testPassRate: =1.0
    windowSize: 10 tasks
  demotionTriggers:
    failedTest: demote-to-0, cooldown 7d
    securityFinding: demote-to-0, cooldown 30d

Per-task event recording:
  Calibration log (.ai-sdlc/dor-calibration-log.jsonl):
    task ID, verdict, confidence, gate findings
  Orchestrator events (events.jsonl):
    Worker state transitions, escalations, failures
  Tool sequences (~/.claude/usage-data/tool-sequences.jsonl):
    Every tool call canonicalised + appended

Corpus aggregators (cli-*-corpus aggregate):
  Read events from disk
  Compute aggregate metrics (approval rate, retry rate, …)
  Output structured JSON for operator review

Promotion path:
  Operator runs cli-X-corpus aggregate
  Reviews metrics against thresholds
  Either: flip flag manually (corpus support)
       OR: spot-check sample of decisions (operator judgment)

Demotion path:
  Triggered automatically by failed-test or security-finding event
  Cooldown enforced via timestamp in autonomy-policy state
```

### Enforcement

- The `AutonomyPolicy` resource is schema-validated
- Failed-test / security-finding events automatically trigger demotion in the orchestrator
- Cooldown is enforced by timestamp comparison; no manual override without an operator PR to the policy file
- Corpus aggregators are CLI binaries — operator must explicitly run them
- Feature-flag promotion runbooks (`docs/operations/*-promotion.md`) document the hybrid path
- The `.ai-sdlc/` directory is in `blockedPaths` so the agent cannot tamper with its own autonomy state

### Variations

- **Per-agent ledger** (`AutonomyPolicy`): agent-level autonomy
- **Per-feature flag promotion**: same discipline applied to framework features
- **DoR calibration corpus**: same discipline applied to admission scoring rules
- **Pattern detection** (`/detect-patterns`): same telemetry corpus, used to propose new automations rather than promote existing ones

## Cross-References

### Relies On Assumptions
- Persistent records of agent behaviour are auditable
- Bidirectional autonomy (promote + demote) is more robust than monotonic
- Metric-based promotion is more reliable than claim-based
- Operator review of corpus aggregates is faster than per-commit review

### Protected By Interceptions
- Schema validation on `autonomy-policy.yaml`
- `blockedPaths` includes `.ai-sdlc/**` so agents cannot self-promote
- Demotion triggers are automatic; no operator opt-out for security findings
- Cooldowns prevent rapid re-promotion after demotion

### Composes With Patterns
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource`
- `ai-sdlc--organizational--calibration-corpus-feedback-loop`
- `ai-sdlc--organizational--feature-flag-gated-experimental`
- `ai-sdlc--organizational--pattern-detection-meta-pattern`

### Instances Across Frameworks
- **BMAD** has no autonomy ledger; agent autonomy is fixed
- **PRD-Taskmaster** `prd-taskmaster--economic--four-mode-autonomy-ladder.md` — has autonomy modes but not a metric-based promotion path
- **Claude Code** `claude-code--economic--autonomy-mode-spectrum.md` — five modes but operator-set, not metric-promoted
- **Spec Kit** does not have a comparable pattern
- AI-SDLC is the only analyzed framework with a **metric-driven autonomy ledger + automatic demotion**

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy at its most operationalised form): the framework treats autonomy as a learned policy with explicit promotion / demotion criteria, not a static permission level. Also serves **quality-theory** (outcome-correct grounding): outcome metrics (approval rate, test pass rate, failed tests, security findings) drive the policy.

## Economic Attributes
- **Cost Tier**: low (record-keeping is cheap; corpus aggregation is operator-triggered)
- **When to Skip**: never for the ledger; advisory for promotion (operator can defer)
- **Tradeoff**: gains evidence-based autonomy escalation at the cost of corpus maintenance + promotion runbook discipline
