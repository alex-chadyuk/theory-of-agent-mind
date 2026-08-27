# Pattern: Runtime Surface Verification

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: test-first
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-verify-skill.md
- **Lines**: 11-26
- **Quote**:
> **Verification is runtime observation.** You build the app, run it, drive it to where the changed code executes, and capture what you see. That capture is your evidence. Nothing else is.
>
> **Don't run tests. Don't typecheck.** CI ran both before you got here — green checks on the PR mean they passed. Running them again proves you can run CI. Not as a warm-up, not "just to be sure," not as a regression sweep after. The time goes to running the app instead.
>
> **Don't import-and-call.** `import { foo } from './src/...'` then `console.log(foo(x))` is a unit test you wrote. The function did what the function does — you knew that from reading it. The app never ran. Whatever calls `foo` in the real codebase ends at a CLI, a socket, or a window. Go there.

### Additional Occurrences

**Surface taxonomy** (system-prompts/skill-verify-skill.md, lines 48-55):
> | Change reaches | Surface | You |
> |---|---|---|
> | CLI / TUI | terminal | type the command, capture the pane |
> | Server / API | socket | send the request, capture the response |
> | GUI | pixels | drive it under xvfb/Playwright, screenshot |
> | Library | package boundary | sample code through the public export — `import pkg`, not `import ./src/...` |
> | Prompt / agent config | the agent | run the agent, capture its behavior |

**Handle hierarchy** (system-prompts/skill-verify-skill.md, lines 68-80):
> Check for existing knowledge before cold-starting:
> - **.claude/skills/*verifier*/**: if one matches your surface, route to it.
> - **.claude/skills/run-**/**: knows how to build and launch.
> - **Neither** — cold start from README/package.json/Makefile. Timebox ~15min.

**No-surface case** (system-prompts/skill-verify-skill.md, lines 59-61):
> **No runtime surface at all** — docs-only, type declarations with no emit, build config that produces no behavioral diff — report **BLOCKED — no runtime surface: (reason).** Don't run tests to fill the space.

**Verification Specialist evidence standard** (system-prompts/agent-prompt-verification-specialist.md, lines 101):
> A check without a Command run block is not a PASS — it's a skip.

## Pattern Description

Claude Code defines verification as runtime observation exclusively. Tests, typechecks, and code reading are explicitly excluded from the definition of verification. The only valid evidence is output captured from the running application at its surface: a terminal pane, a curl response, a screenshot, a captured console log.

The framework provides a surface taxonomy to guide the agent to the right observation point: CLI changes → run the command and capture the pane; API changes → curl the endpoint and capture the response; GUI changes → drive it under Playwright and screenshot; library changes → import from the public export and exercise it. Each change type has a specific observation method and a prohibited shortcut (don't run tests, don't import from src/, don't typecheck).

The surface taxonomy includes a no-surface case: documentation-only changes, type declarations with no emit, and build config with no behavioral diff. For these, the agent must report BLOCKED with a reason rather than substituting test runs.

## Underlying Theory

Tests confirm the happy path. Code reading confirms the author's intent. Neither confirms runtime behavior. The framework's theory is that the most common verification failure is proxying runtime evidence with code-level evidence: running tests instead of running the app, reading the handler instead of hitting the endpoint.

This proxying is systematically appealing to LLMs because tests and typechecks are more tractable than running applications. Running an application requires: knowing how to start it, having the right environment, navigating to the relevant feature, and capturing output. Each step has failure modes. Tests pass or fail cleanly. The framework's response is to treat the tractability of tests as their disqualification: the ease of running tests is precisely why they are not verification.

The verifier skill hierarchy (verifier skill → run skill → cold start) addresses the "I can't run the application" rationalization by providing a 15-minute timebox and an explicit escalation path rather than accepting "can't verify" as a default.

## Mechanism

### Structure
Verification workflow:
1. Establish the full diff range (git log, git diff, gh pr diff)
2. Identify the surface (where does the change reach users?)
3. Get a handle (verifier skill → run skill → cold start from README)
4. Drive the surface: run the app, exercise the changed code, capture output
5. Extend: break it (empty input, huge input), combine it, wander

Evidence capture:
- Stdout, response bodies, screenshots, pane dumps
- Captured output is evidence; memory is not

Verdict:
- PASS: runtime observation confirms the change
- FAIL: runtime observation contradicts the change
- BLOCKED: cannot reach a state where the change is observable (not a verdict on correctness)

### Enforcement
- "Verification is runtime observation. Nothing else is." — categorical definition
- "Don't run tests. Don't typecheck." — explicit prohibition with reason (CI already ran them)
- "Don't import-and-call" — specific prohibition against the most common substitution
- BLOCKED verdict for no-surface cases prevents test substitution in the no-surface case
- "A check without a Command run block is not a PASS — it's a skip" (Verification Specialist)

### Variations
- **Verify skill**: runtime surface verification for PR/change validation
- **Verification Specialist**: runtime verification plus adversarial probes after claim scanning
- **Worker protocol**: workers run tests as part of their completion protocol (runtime tests, not code reading)

## Cross-References

### Relies On Assumptions
- Tests confirm the happy path but not runtime correctness
- Code reading confirms the author's intent but not runtime behavior
- All changes (including library changes, API changes) have a runtime surface reachable within 15 minutes
- LLMs systematically substitute tractable proxies (tests, code reading) for runtime observation

### Protected By Interceptions
- Explicit prohibition of test-running as verification
- BLOCKED verdict for no-surface cases (prevents test substitution as a workaround)
- "Read your plan back before running" — catches CI-rerun plans before they start
- Self-indictment metacognition: "Let me start the server and check the code — no. Start the server and hit the endpoint."

### Composes With Patterns
- adversarial-claim-scanning (scan identifies what to verify; this pattern governs how to verify it)
- self-indictment-metacognition (the "I don't have a browser" rationalization is explicitly addressed)
- artifact-cascade (the verifier skill and run skill are artifacts that make surface access faster)

### Instances Across Frameworks
- **Superpowers**: verify-before-claim requires running verification commands but does not distinguish runtime surface from CI
- No other analyzed framework explicitly prohibits test-running and typechecking as verification substitutes
- Claude Code's runtime-surface-only definition with an explicit surface taxonomy is unique
