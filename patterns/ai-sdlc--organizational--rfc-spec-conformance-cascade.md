# Pattern: RFC → Spec/Schemas → Reference Implementation → Conformance Cascade

## Metadata
- **Framework**: AI-SDLC (spec v1alpha1)
- **Domain**: organizational
- **Pattern Type**: artifact-cascade (with knowledge-accumulation component)
- **Rigidity**: mandatory (for spec evolution)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CHARTER.md / spec/rfcs/README.md (Registry table; described in framework report)
- **Lines**: framework report `ai-sdlc.md` lines 161-170
- **Quote** (from framework report):
> ├── spec/                            — normative spec + RFC corpus
> │   ├── spec.md                      — Resource Model, Spec/Status split, Conformance levels
> │   ├── adapters.md, agents.md, autonomy.md, glossary.md, metrics.md, policy.md, primer.md
> │   ├── rfcs/                        — 30+ RFCs (RFC-0001 through RFC-0033, gaps at 20/21/27)
> │   ├── schemas/                     — 17 JSON schemas (pipeline, agent-role, quality-gate, autonomy-policy, adapter-binding, common, refinement-verdict.v1, orchestrator-events.v1, dor-config.v1, deps-snapshot.v1, design-intent-document, design-system-binding, database-branch-pool, worktree-pool, sa-exemplar, subscription-plan, rfc, plus artifacts/*.schema.json)
> │   ├── schemas/artifacts/           — implementation, plan, pr, review, validation
> │   └── examples/                    — example resource files

### Additional Occurrences

**RFC lifecycle** (CLAUDE.md "RFCs" section):
> **Lifecycle field** (frontmatter, separate from sign-off checklist): `Draft` → `Ready for Review` → `Signed Off` → `Implemented`, or `Superseded`. Drafts land on main early — sign-off doesn't gate visibility.

**Registry** (CLAUDE.md):
> **Number lookup**: the canonical registry of every shipped, in-flight, withdrawn, and reserved RFC number is the [Registry](spec/rfcs/README.md#registry) table in `spec/rfcs/README.md` (AISDLC-165). To pick the next available number, read the "Next available number" line at the bottom of that table — do NOT scan the filesystem, the registry includes reservations that have no file yet.

**Three-SDK reference impl** (`sdk-go/`, `sdk-python/`, `sdk-typescript/`): vendor-neutral implementations of the resource model from spec schemas.

**Conformance suite** (`conformance/runner/` + `conformance/tests/v1alpha1/`): "exercises adopter implementations against the spec."

**Reference implementation** (`reference/`): one canonical implementation per spec component (adapters, agents, audit, builders, compliance, core, metrics, policy, reconciler, security, telemetry, utils).

## Pattern Description

The framework's evolution follows a strict cascade from idea to enforcement:

```
1. RFC (spec/rfcs/RFC-NNNN-<slug>.md)
   - Draft → Ready for Review → Signed Off → Implemented (lifecycle field)
   - Registered in spec/rfcs/README.md Registry table
   - Drafts land on main early; sign-off doesn't gate visibility

2. Spec doc (spec/spec.md + spec/adapters.md / agents.md / autonomy.md / etc.)
   - Normative text describing the resource model, conformance levels

3. JSON Schemas (spec/schemas/*.schema.json + spec/schemas/artifacts/*)
   - 17 schemas covering every resource Kind + artefact type
   - Validated at runtime by orchestrator and CLI binaries

4. SDK types (sdk-go, sdk-python, sdk-typescript)
   - Generated from / consistent with schemas
   - Vendor-neutral — adopters in any language can implement

5. Reference implementation (reference/)
   - Canonical implementation per spec component
   - Demonstrates spec compliance in TypeScript

6. Conformance suite (conformance/runner/, conformance/tests/v1alpha1/)
   - Exercises adopter implementations against the spec
   - Black-box test suite — adopters run it against their impl

7. Production implementation (pipeline-cli/, orchestrator/, ai-sdlc-plugin/)
   - The dogfooded implementation the framework ships
```

Each layer is **mandatory before the next promotes**:
- An RFC must reach `Signed Off` before its schemas can be added to `spec/schemas/`
- Schemas must exist before SDK types can be generated
- SDK types must exist before reference implementation can demonstrate the spec
- Reference implementation must exist before conformance tests can be written
- Conformance tests must pass before adopter implementations are blessed

The pattern is the framework's **self-evolution contract** — it constrains how the framework can change.

## Underlying Theory

The framework's belief: **a spec without schemas is aspirational; schemas without reference impl are untested; reference impl without conformance suite is unverifiable; and the framework's own implementation must be subject to the same conformance contract as adopters.** Four motivating ideas:

1. **Multi-vendor portability**: the framework wants adopters to implement AI-SDLC in any language. The schema + SDK + conformance cascade makes this possible without prescribing a specific runtime.

2. **Self-discipline via dogfooding**: the framework's *own* implementation (pipeline-cli, orchestrator, ai-sdlc-plugin) must pass the conformance suite. This catches "spec said X, implementation does Y" drift.

3. **Auditable change history**: every RFC is registered, lifecycle-tracked, and discoverable via the Registry table. The framework's evolution is a public record, not maintainer-private knowledge.

4. **Reservation discipline**: the Registry includes reservations (RFC numbers claimed but not yet filed). Scanning the filesystem misses these; reading the Registry doesn't. The framework rules against `ls spec/rfcs/` for next-number lookup.

The pattern reflects CNCF-style governance ethos: the framework positions itself as an open, vendor-neutral spec rather than a single-vendor product, and the cascade is the structural form of that positioning.

## Mechanism

### Structure

```
For a new framework feature:

1. Author RFC (spec/rfcs/RFC-NNNN-<slug>.md)
   - Frontmatter: lifecycle: Draft
   - Register in spec/rfcs/README.md Registry table
   - Land on main early (sign-off doesn't gate visibility)

2. Iterate on RFC body
   - Move lifecycle: Draft → Ready for Review
   - PRs review the design

3. Sign off
   - Lifecycle: Signed Off
   - Author JSON schema if the RFC introduces new resource Kinds or artefacts

4. Implement
   - Update spec/schemas/ with new schemas
   - Update SDK types in sdk-go / sdk-python / sdk-typescript
   - Implement in reference/ (or update existing reference impl)
   - Add conformance tests in conformance/tests/v1alpha1/

5. Production implementation
   - Update pipeline-cli / orchestrator / ai-sdlc-plugin to match
   - Dogfood via the framework's own pipeline

6. Lifecycle: Implemented
   - RFC frontmatter updated
   - Registry table updated

If superseded:
   - Lifecycle: Superseded → <new RFC number>
   - Original RFC stays for reference
```

### Enforcement

- The Registry table in `spec/rfcs/README.md` is the canonical lookup; CLAUDE.md explicitly warns against filesystem scans
- Schema validation at runtime catches implementations that drift from the spec
- Conformance suite (`conformance/tests/v1alpha1/`) tests every adopter implementation against the same contract
- `scripts/check-rfc-docs.mjs` enforces the legacy `status:` field for `requiresDocs` gating
- The framework's own implementation passes its own conformance suite
- RFC numbering uses reservation discipline (Registry includes claimed-but-unfiled numbers)

### Variations

- **New resource Kind**: full cascade (RFC → schema → SDK → reference → conformance → production)
- **Tweak to existing Kind**: schema update + SDK regenerate + reference impl update + conformance test added
- **Process change** (e.g., new lifecycle stage): RFC + docs update; no schema
- **Withdrawn RFC**: Registry retains the number with `lifecycle: Withdrawn`; no schema, no implementation
- **Superseded RFC**: same number retained; lifecycle field updated; new RFC takes over

## Cross-References

### Relies On Assumptions
- Multi-vendor portability is a desirable goal worth the formalism
- JSON Schema + multi-language SDKs are sufficient for cross-implementation contracts
- Conformance suites are reliable verification of adopter implementations
- Self-dogfooding catches spec/impl drift

### Protected By Interceptions
- Schema validation at every consumption point
- Conformance suite as the cross-impl contract
- RFC lifecycle gates (Signed Off before Implemented)
- Registry table prevents number collisions / orphan numbers

### Composes With Patterns
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource` (the schemas the cascade produces)
- `ai-sdlc--organizational--autonomy-ledger-with-promotion-criteria` (feature flags + corpus aggregators feed the "Implemented" decision)
- `ai-sdlc--organizational--artifact-cascade-issue-to-pr` (per-PR cascade is the same pattern at a smaller scale)
- `ai-sdlc--organizational--feature-flag-gated-experimental`

### Instances Across Frameworks
- **Spec Kit** has spec → plan → tasks cascade; AI-SDLC's spec-evolution cascade is broader (RFC → schema → SDK → conformance)
- **OpenSpec** has CLI-JSON contracts but no comparable multi-language SDK + conformance suite
- **BMAD** has its own RFC-style governance but no schemas or conformance suite
- **PRD-Taskmaster** has no comparable pattern
- AI-SDLC is the most CNCF-aligned governance in the analyzed KB

### Theory Linkage
Serves **specification-theory** (formal-translation extreme): the framework treats spec evolution as a multi-stage cascade with explicit schema + SDK + conformance gates. Also serves **externalization-theory** (prosthetic-cognition for the framework itself): the framework's collective knowledge is externalised to RFCs + schemas + reference impl, not held in maintainers' heads.

## Economic Attributes
- **Cost Tier**: high (schemas + SDKs + reference impl + conformance suite + RFCs require ongoing maintenance)
- **When to Skip**: process-only changes can skip schemas + SDKs; advisory features can skip conformance tests
- **Tradeoff**: gains multi-vendor portability + auditable spec evolution at the cost of substantial framework infrastructure
