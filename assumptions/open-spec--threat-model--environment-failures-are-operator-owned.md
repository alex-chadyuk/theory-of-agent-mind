# Assumption: Environment Failures Are Operator-Owned, Not Framework-Mitigated

## Metadata
- **Framework**: OpenSpec
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 158–162
- **Quote**:
> **Context hygiene**: OpenSpec benefits from a clean context window. Clear your context before starting implementation and maintain good context hygiene throughout your session.

### Supporting Evidence
- **File**: package.json, lines 59–61 — `engines.node: ">=20.19.0"`; runtime is user/CI-owned, not verified in-app beyond npm engines.
- **File**: docs/getting-started.md (if present) — typical flows assume `openspec` on PATH after global install; no in-framework remediation if CLI is missing beyond error messages.
- **Absence**: No documented circuit-breaker for corrupt YAML, disk-full, or JSON parse failures beyond standard Node errors — contrast with BMAD three-failure HALT or Claude Code's BLOCKED/PARTIAL verdict model.

## The Assumption

OpenSpec treats **operational and environmental reliability** (Node version, disk, PATH, IDE integration, healthy JSON from the CLI, readable `openspec/config.yaml`) as **outside the framework's guarantee surface**. The README pushes **context-window hygiene** onto the human/host agent rather than providing compaction, hooks, or recovery playbooks. When the environment misbehaves, the expected fix is **operator intervention**, not a first-class OpenSpec degraded mode.

## Why This Is an Assumption

A framework could instead embed **explicit environment contracts** (pre-flight checks, retry policies, structured error taxonomies, offline mode) or **session-start validation** of tool and CLI health. OpenSpec chooses a thin CLI plus markdown artifacts; resilience is implied by conventional dev practices, not encoded.

## Implications

Documentation and skills assume a competent operator and a working toolchain. CI failures are invisible to OpenSpec's LLM layer unless surfaced by the host. This keeps the codebase small but leaves **availability and observability** as integration problems for adopters.

## Dependencies and Conflicts

### Depends On
- Host agent can run shell commands and surface stderr to the user
- Node runtime meets `engines` constraint

### Conflicts With
- Frameworks that treat environment failures as first-class workflow states (e.g., claude-code BLOCKED/PARTIAL model in analyzed KB)

### Related Patterns
- `open-spec--cognitive--resource-estimation-context-cap-cli-budget.md` (bounded `context` field — partial mitigation of config bloat, not general env resilience)

### Related Interceptions
- Telemetry CI auto-disable (reduces false signal in automated environments)

### Theory Linkage
- Supports **Error Theory** leaning **architectural** for *some* classes (strict markdown, CLI contract) while **psychological/operator** for context hygiene; **Externalization Theory** assumes files + CLI suffice without runtime supervision.
