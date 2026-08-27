# Pattern: Declarative Governance as YAML Resource

## Metadata
- **Framework**: AI-SDLC (spec v1alpha1)
- **Domain**: organizational
- **Pattern Type**: context-injection (with knowledge-accumulation component)
- **Rigidity**: mandatory (for spec-conformant adopters)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 1-36
- **Quote**:
> apiVersion: ai-sdlc.io/v1alpha1
> kind: AgentRole
> metadata:
>   name: coding-agent
>   labels:
>     ai-sdlc.io/component: dogfood
> spec:
>   role: coding-agent
>   goal: Fix bugs and implement small features
>   constraints:
>     maxFilesPerChange: 15
>     requireTests: true
>     blockedPaths:
>       - '.github/workflows/**'
>       - '.ai-sdlc/**'
>     blockedActions:
>       - 'gh pr merge*'
>       - 'git merge*'
>       - 'git push --force*'
>       - ...

### Additional Occurrences

**Resource model** (framework report `ai-sdlc.md` lines 263-285): every governance artefact is a Kubernetes-style YAML resource (`apiVersion`, `kind`, `metadata`, `spec`):
- `AgentRole` (.ai-sdlc/agent-role.yaml)
- `AutonomyPolicy` (.ai-sdlc/autonomy-policy.yaml)
- `DorConfig` (.ai-sdlc/dor-config.yaml)
- `Pipeline` (.ai-sdlc/pipeline.yaml)
- `QualityGate` (.ai-sdlc/quality-gate.yaml)
- `IssueTrackerAdapterBinding` (.ai-sdlc/adapter-binding.yaml, adapter-binding-backlog.yaml)
- `TrustedReviewers` (.ai-sdlc/trusted-reviewers.yaml)

**Schemas** (`spec/schemas/*.schema.json`, 17 files): JSON Schemas for every resource type, validated at orchestrator startup.

**Conformance suite** (`conformance/tests/v1alpha1/`): exercises adopter implementations against the spec.

**SDKs** (`sdk-go/`, `sdk-python/`, `sdk-typescript/`): vendor-neutral implementations of the resource model.

**Quality gate enforcement levels** (`.ai-sdlc/quality-gate.yaml`):
> three example gates with `advisory | soft-mandatory | hard-mandatory` enforcement + maintainer override.

**Autonomy policy** (`.ai-sdlc/autonomy-policy.yaml`):
> 6-level autonomy ladder + promotion/demotion criteria
> promotion criteria (`approval-rate ≥ 0.95`, `test-pass-rate ≥ 1.0`);
> demotion triggers (failed-test → demote-to-0 7d; security-finding → demote-to-0 30d).

## Pattern Description

The framework's governance is encoded as **declarative YAML resources** following a Kubernetes-style `apiVersion / kind / metadata / spec` shape. Every operational rule the agent must follow has a corresponding YAML resource:

| Resource Kind | File | Encodes |
|---------------|------|---------|
| `AgentRole` | `.ai-sdlc/agent-role.yaml` | blockedActions, blockedPaths, maxFilesPerChange, requireTests |
| `AutonomyPolicy` | `.ai-sdlc/autonomy-policy.yaml` | Autonomy ladder, promotion/demotion criteria, cooldowns |
| `DorConfig` | `.ai-sdlc/dor-config.yaml` | evaluationMode, rubricVersion, auto-pass rules |
| `Pipeline` | `.ai-sdlc/pipeline.yaml` | Stages, triggers, branching pattern |
| `QualityGate` | `.ai-sdlc/quality-gate.yaml` | Per-gate enforcement level + maintainer override |
| `IssueTrackerAdapterBinding` | `.ai-sdlc/adapter-binding*.yaml` | GitHub / Backlog.md binding |
| `TrustedReviewers` | `.ai-sdlc/trusted-reviewers.yaml` | ed25519 pubkey registry for attestation |

Each resource has:
1. **A JSON Schema** in `spec/schemas/` validated at orchestrator startup (refusal on schema violation)
2. **A conformance test** in `conformance/tests/v1alpha1/` for adopter implementations
3. **An SDK type** in `sdk-go` / `sdk-python` / `sdk-typescript` (vendor-neutral)
4. **A read surface** (hook, MCP tool, or CLI) that consumes the resource

The pattern is **read-only to the agent** — `.ai-sdlc/**` is in `agent-role.yaml` `blockedPaths`, so the agent cannot tamper with its own governance. Edits go through PRs reviewed by humans (or the framework's own governance change-management).

## Underlying Theory

The framework's belief: **governance encoded as imperative prose drifts; governance encoded as declarative YAML stays auditable, versioned, and machine-readable.** Three convergent benefits:

1. **Single source of truth**: the same YAML is read by hooks (`enforce-blocked-actions.js`), MCP tools (`get_governance_context`), conformance tests, and SDK consumers. No drift between "what the prompt says" and "what the hook enforces".

2. **Cross-implementation portability**: the Go/Python/TypeScript SDKs all consume the same resource model. An adopter can implement AI-SDLC in any language by conforming to the schemas.

3. **Auditable change history**: governance changes go through PRs reviewed by humans. The schema validator refuses malformed changes; the conformance suite catches regressions. The framework's own governance is dogfooded through its own pipeline.

The Kubernetes-style resource shape is intentional — it's a familiar formalism for "declarative state with reconcilers". The pattern composes with the orchestrator's reconciliation loop: the loop reads the resource state and reconciles toward it.

The agent's blockedPaths inclusion of `.ai-sdlc/**` is the **firewall**: the governance state cannot be mutated by the entity it governs.

## Mechanism

### Structure

```
spec/
├── schemas/
│   ├── agent-role.schema.json
│   ├── autonomy-policy.schema.json
│   ├── dor-config.v1.schema.json
│   ├── pipeline.schema.json
│   ├── quality-gate.schema.json
│   └── ...
├── examples/                # example resource files per kind
└── adapters.md / agents.md / autonomy.md / policy.md  # spec docs

.ai-sdlc/
├── agent-role.yaml          # validated against agent-role.schema.json
├── autonomy-policy.yaml     # validated against autonomy-policy.schema.json
├── dor-config.yaml
├── pipeline.yaml
├── quality-gate.yaml
├── adapter-binding.yaml
├── adapter-binding-backlog.yaml
├── trusted-reviewers.yaml
├── orchestrator-failure-patterns.yaml  # validated at orchestrator startup
└── review-policy.md         # markdown (calibration text, not declarative resource)

sdk-{go, python, typescript}/
└── types matching schemas, reconcilers, builders
```

### Enforcement

- JSON Schemas validate every resource at the point of consumption (orchestrator startup, hook load, CLI invocation)
- Unknown keys in `orchestrator-failure-patterns.yaml` cause orchestrator refusal (Q9 strict mode)
- `.ai-sdlc/**` is in `agent-role.yaml` `blockedPaths` — agent cannot edit governance
- `.github/workflows/**` is also in blockedPaths so CI workflows are read-only to the agent
- Quality gates declare `enforcement: hard-mandatory | soft-mandatory | advisory` with explicit override semantics
- The PreToolUse hook (`enforce-blocked-actions.js`) reads `agent-role.yaml` directly, no caching, so changes take effect on next session
- The conformance suite exercises each resource's schema + behaviour across adopter implementations

### Variations

- **Hard governance** (`AgentRole`, `TrustedReviewers`): orchestrator/hooks refuse on violation
- **Soft governance** (`QualityGate` with `enforcement: soft-mandatory`): can be overridden by maintainer role
- **Advisory governance** (`AutonomyPolicy` promotion criteria): records recommendations, no enforcement
- **Calibration markdown** (`review-policy.md`, `review-principles.md`): not declarative schema, but is read by reviewer agents as calibration text

## Cross-References

### Relies On Assumptions
- YAML + JSON Schema is sufficient formalism for governance state
- Adopters benefit from vendor-neutral schemas + multi-language SDKs
- Read-only governance (blockedPaths) is structurally enforceable
- Conformance tests prevent adopter drift

### Protected By Interceptions
- `enforce-blocked-actions.js` PreToolUse hook denies writes to `.ai-sdlc/**`
- Schema validation at every consumption point
- The CI verifier reads from the same schemas as the orchestrator
- Pubkey registration (`init-signing-key` onboarding PR) requires human review

### Composes With Patterns
- `ai-sdlc--behavioral--just-in-time-context-via-mcp` (MCP tools surface the YAML to subagents)
- `ai-sdlc--organizational--session-start-context-injection`
- `ai-sdlc--organizational--conformance-suite-as-cross-implementation-contract`
- `ai-sdlc--organizational--governance-as-blocked-path`

### Instances Across Frameworks
- **Spec Kit** uses constitution-as-cascade-anchor for similar declarative governance, but as markdown not YAML
- **OpenSpec** has CLI-JSON contracts but not a Kubernetes-style resource model
- **PRD-Taskmaster** uses CLAUDE.md for governance, not schemaful YAML
- **BMAD** uses agent role files, not a declarative resource model
- AI-SDLC is the most spec-formalised governance in the analyzed KB

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end): governance is fully externalised to YAML files; agents never carry governance state in their context window — they read from the file. Also serves **compliance-theory** (structure-based): the JSON Schema validators are the structural enforcement; YAML cannot encode a violation that survives validation.

## Economic Attributes
- **Cost Tier**: low (YAML reads are cheap; schemas are validated once)
- **When to Skip**: never — the resource model is the framework's substrate
- **Tradeoff**: gains auditable, versioned, multi-language-portable governance at the cost of schema maintenance + conformance suite operation
