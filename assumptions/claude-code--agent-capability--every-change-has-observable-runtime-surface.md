# Assumption: Every Code Change Has an Observable Runtime Surface

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-verify-skill.md
- **Lines**: 11-14
- **Quote**:
> **Verification is runtime observation.** You build the app, run it, drive it to where the changed code executes, and capture what you see. That capture is your evidence. Nothing else is.

### Supporting Evidence
- **File**: system-prompts/skill-verify-skill.md, Lines 56-59
> **No runtime surface at all** — docs-only, type declarations with no emit, build config that produces no behavioral diff — report **BLOCKED — no runtime surface: (reason).** Don't run tests to fill the space.

- **File**: system-prompts/skill-verify-skill.md, Lines 53-56
> **Internal function? Not a surface.** Something in the repo calls it and that caller ends at one of the rows above. Follow it there. A bash security gate's surface isn't the function's return value — it's the CLI prompting or auto-allowing when you type the command.

- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 40-51
> **Frontend changes**: Start dev server → check your tools for browser automation...
> **Backend/API changes**: Start server → curl/fetch endpoints...
> **CLI/script changes**: Run with representative inputs...

## The Assumption

The verify skill and the Verification Specialist both operate on the assumption that every meaningful code change produces an observable runtime surface — a CLI, API endpoint, GUI, library package boundary, or CI workflow — where the change can be directly exercised. This assumption is strong enough that the frameworks define "BLOCKED" (not "FAIL") for the rare exception: docs-only changes and pure type declarations. The normal path is always: find the surface, reach it, capture evidence.

## Why This Is an Assumption

Many important code changes are not directly observable at a runtime surface. Configuration changes may only manifest under specific load conditions. Internal utility function changes may only differ observably at the limit of edge cases. Security improvements (removing a vulnerability) are observable only by the absence of a bad behavior, which may require adversarial probing that wasn't possible before the fix. A framework skeptical of this assumption would provide degraded verification paths for such changes rather than treating them as "BLOCKED — no runtime surface."

## Implications

The runtime-observation-only requirement means that changes to types, documentation, build configuration, and internal utilities are either unverifiable under this framework (BLOCKED) or require the verifier to trace the call chain all the way to a user-facing surface. This can make verification expensive or impossible for large refactors, where the surface is theoretically reachable but the path through the call chain is very long. The framework accepts this cost in exchange for the guarantee that PASS always means "I ran it and observed it."

## Dependencies and Conflicts

### Depends On
- The application can actually be started/run in the verification context (dev server, CLI, etc.)
- Verifier skills and run skills provide correct "handles" for reaching the surface
- The change's observable behavior differs from pre-change behavior (otherwise no signal)

### Conflicts With
- Changes to internal logic where the surface behavior is provably identical (safe refactors)
- Verification in CI environments without UI/browser capabilities
- The Verification Specialist's environmental-blocker PARTIAL verdict, which acknowledges some surfaces are unreachable

### Related Patterns
- Verifier skill hierarchy: verifier skill > run skill > cold start
- Surface-first verification pattern (find the surface before planning any steps)

### Related Interceptions
- "Don't run tests. Don't typecheck." — explicit rejection of test-running as a verification substitute

### Theory Linkage
- Epistemological stance: only observation counts as knowledge; code reading and test execution are interpretations, not evidence
- Anti-hallucination through grounding: forcing agents to interact with running systems prevents fabricated PASS verdicts
