# Pattern: Single Source of Truth + Thin Host Adapters

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: artifact-cascade (one source → many adapters)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: docs/agent-portability.md
- **Lines**: 26-30
- **Quote**:
> ## Adapter Rule
>
> Keep adapters thin. When a host supports skills or hooks, point it at the
> existing `skills/` and `hooks/` files. When a host only supports project
> instructions, keep its copied rule text aligned with `AGENTS.md`.

### Additional Occurrences
- **docs/agent-portability.md:2-6** — "The skills in `skills/` hold the core behavior; host-specific files are adapters that make that behavior easy to load in a given agent."
- **docs/agent-portability.md:9-24** — the 13-host adapter table; each row points back at shared `skills/`, `hooks/`, or `AGENTS.md`.
- **Two sources of truth, by tier**: `skills/ponytail/SKILL.md` is the *runtime* source of truth (framework report:62, 110); `AGENTS.md` is the *canonical compact* source the five Tier-D thin copies must match (`scripts/check-rule-copies.js:15-16`).
- **scripts/check-rule-copies.js:19-25** — the five Tier-D copies (Cursor/Windsurf/Cline/Copilot/Kiro) are enforced as byte-equal to the AGENTS.md body.

## Pattern Description

One behavioral ruleset is authored once and projected onto 13 host platforms through deliberately *thin* adapters. The rule "Keep adapters thin" is explicit: an adapter never re-states the behavior, it only points the host at the shared `skills/`/`hooks/` files (for hook/skill-capable hosts) or holds a copy of `AGENTS.md` (for instruction-only hosts). The behavior lives in two canonical artifacts — `skills/ponytail/SKILL.md` (the long runtime source) and `AGENTS.md` (the compact copy-source) — and everything else is plumbing.

The adapters fan out across four tiers of host capability (full plugin → per-turn injection → extension/manifest → instruction-only thin copy), but the *content* never forks: each tier is a different delivery mechanism for the same single ruleset. This is an artifact-cascade where the cascade is across *integration targets*, not across *workflow stages* — the framework's "fan-out" is to platforms, not to agents or phases.

## Underlying Theory

The belief is that a portable behavioral skill must run on many heterogeneous hosts (Claude Code, Codex, Cursor, Gemini, OpenCode, pi, ...), and that **duplicating the behavior per host guarantees divergence** — copies drift, hosts get inconsistent versions, and the "same" skill behaves differently depending on where it runs. Centralizing the behavior in one (or two canonical) source(s) and keeping adapters thin minimizes the surface where drift can occur: an adapter that only *points* at the source cannot drift, and a copy that is *byte-checked* against the source is forced not to.

The pattern amplifies portability without sacrificing consistency: the framework can claim "same behavior everywhere" because there is structurally one behavior, projected. The two-source split (runtime SKILL.md vs compact AGENTS.md) is a pragmatic concession — instruction-only hosts can't load a long skill file, so a compressed canonical copy exists for them — but the drift-guard then ties the two together by asserting shared invariant phrases survive in both (see the drift-guard pattern). Thin-ness is the load-bearing discipline: the thinner the adapter, the less there is to keep in sync.

## Mechanism

### Structure
```
SOURCE (authored once):
    skills/ponytail/SKILL.md   (runtime source of truth, long)
    AGENTS.md                  (canonical compact copy-source)

ADAPTERS (thin projections), by host capability tier:
    Tier A full plugin     → point at skills/ + hooks/ + commands/  (no content)
    Tier B per-turn inject  → point at shared instruction builder    (no content)
    Tier C extension        → contextFileName → AGENTS.md             (no content)
    Tier D instruction-only → byte-copy of AGENTS.md body            (content, drift-guarded)
```

### Enforcement
- The "Keep adapters thin" rule is documented prose (`docs/agent-portability.md`).
- For the only tier that *copies* content (Tier D), `scripts/check-rule-copies.js` byte-compares the five copies to the AGENTS.md canonical body (stripping host-specific frontmatter) and fails CI on any drift (`.github/workflows/test.yml`).
- For the pointer tiers (A/B/C) there is nothing to enforce — they hold no behavioral content, which is the point.

### Variations
- **Pointer adapters** (Tiers A/B/C): reference shared files; zero copied behavior.
- **Copy adapters** (Tier D, instruction-only hosts that can't load skills): hold a byte-identical copy of AGENTS.md, machine-enforced.
- **Hook duplication sub-variant**: the two hooks are duplicated per full-plugin host (Claude `hooks.json` vs Copilot `copilot-hooks.json`) with host-specific env-var expansion (framework report:126) — adapter thinness applied to hooks too, with the shared `getPonytailInstructions` builder underneath.

## Cross-References

### Relies On Assumptions
- Duplicated behavior across hosts will inevitably drift.
- Hosts are heterogeneous in capability (some take skills, some only instructions), so one delivery mechanism cannot serve all.
- A thin adapter (pointer or byte-checked copy) is structurally incapable of silent divergence.

### Protected By Interceptions
- `ponytail--organizational--drift-guard-invariant-canary` (byte-checks the copy adapters and asserts invariant phrases).

### Composes With Patterns
- `ponytail--organizational--drift-guard-invariant-canary` (the enforcement layer)
- `ponytail--organizational--shared-context-injection-builder` (the shared `getPonytailInstructions` that the pointer adapters all call)
- `ponytail--organizational--layered-fallback-ruleset-redundancy` (the degraded copy when the source is unreadable)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--organizational--declarative-governance-as-yaml-resource.md` — single declarative source consumed by multiple mechanisms; ponytail's source is prose-behavioral rather than YAML-governance.
- **bmad** `bmad--organizational--config-driven-context-injection.md` — config drives injection from one source.
- Distinctive: ponytail's cascade is across *13 integration hosts* rather than across pipeline stages — a portability cascade, not a workflow cascade.

### Theory Linkage
Serves a **portability/consistency theory**: a behavioral skill's value is proportional to how many hosts run it *identically*; divergence destroys the "same behavior everywhere" claim. Thin adapters + a single source are the structural guarantee of identical behavior across a fragmented agent-tooling ecosystem.

## Economic Attributes
- **Cost Tier**: low — authoring once and projecting is cheaper than maintaining 13 forks.
- **When to Skip**: a single-host tool with no portability goal would not need this; ponytail's entire value proposition is portability, so it never skips.
- **Tradeoff**: gains consistency and low maintenance across many hosts at the cost of a small amount of adapter plumbing and a CI drift-check.
