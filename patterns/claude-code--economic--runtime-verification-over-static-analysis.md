# Pattern: Runtime Verification Over Static Analysis

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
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

**Verdict definition: PASS requires runtime** (skill-verify-skill.md, lines 154-157):
> **PASS** — you ran the app, the change did what it should at its surface. Not: tests pass, builds clean, code looks right.

**Handle hierarchy encodes time budget** (skill-verify-skill.md, lines 68-81):
> Check for existing knowledge before cold-starting:
> - `.claude/skills/*verifier*/` — if one matches your surface... route to it.
> - `.claude/skills/run-*/` — knows how to build and launch. Use its primitives as your handle.
> - **Neither** — cold start from README/package.json/Makefile. Timebox ~15min. Stuck → BLOCKED with exactly where...

**Self-check for CI rerun** (skill-verify-skill.md, lines 94-96):
> **Read your plan back before running.** If every step is build / typecheck / run test file — you've planned a CI rerun, not a verification. Find a step that reaches the surface or report BLOCKED.

**BLOCKED is legitimate, not a failure hedge** (skill-verify-skill.md, lines 156-161):
> **BLOCKED** — couldn't reach a state where the change is observable, or no runtime surface exists. Not a verdict on the change.

## Pattern Description

Claude Code's verify skill makes an explicit cost-benefit claim about verification methods: running tests and typechecks is not verification — it is CI replication, which has already been done for zero additional benefit. The economic value of the verify skill comes entirely from runtime observation at the application surface.

The framework defines a surface hierarchy (CLI / API / GUI / library boundary / agent / CI workflow) and requires the verifier to reach the appropriate surface before issuing any verdict. Code reading, test running, and import-and-call are all explicitly ruled out as evidence sources.

The "when in doubt, FAIL" verdict policy is an asymmetric cost calculation made explicit: false PASS ships broken code (high recovery cost); false FAIL costs one more human review (low recovery cost). Ambiguity should therefore resolve toward FAIL.

The handle hierarchy (verifier skill → run skill → cold start with 15-minute timebox → BLOCKED) is a graduated investment schedule: use the cheapest path to the surface first, escalate only when needed, accept BLOCKED rather than substitute cheaper-but-invalid evidence (tests).

## Underlying Theory

The framework's implicit claim: **the marginal value of re-running tests is near zero given CI has already run them; the marginal value of runtime observation at the application surface is high because integration failures live at seams, not in unit tests**.

Static analysis (code reading, typechecking, test running) proves that individual pieces are internally consistent. Runtime observation proves that pieces compose correctly. The seam between a changed function and its callers, between API contract and client, between state management and UI render — these are where bugs hide. The verify skill's economics are calibrated to the hypothesis that integration bugs are the high-value failure mode.

The BLOCKED verdict is economically interesting: it acknowledges that the cost of reaching some surfaces exceeds the value of the verification. A docs-only change has no runtime surface; spending 15 minutes trying to observe a non-observable change destroys value. The framework explicitly licenses stopping.

## Mechanism

### Structure
1. Establish full diff range (`git diff @{u}..`, not just HEAD~1)
2. Identify surface type from the change (CLI / API / GUI / library / agent / CI)
3. Find cheapest handle: verifier skill → run skill → cold start (15-min timebox)
4. Drive the surface: smallest path to execute the changed code
5. After confirming the claim, push adversarially: empty input, huge input, adjacent code
6. Capture evidence: stdout, response bodies, screenshots, pane dumps
7. Issue verdict: PASS (runtime confirms) / FAIL (runtime denies or claim-diff mismatch) / BLOCKED (surface unreachable)

### Enforcement
- "Don't run tests" / "don't typecheck" are explicit prohibitions, not suggestions
- Plan self-check: "if every step is build/typecheck/run test file — you've planned a CI rerun"
- PASS requires "you ran the app" — verdict definition prohibits test-based PASS
- BLOCKED is a legitimate outcome — removes pressure to substitute invalid evidence
- 15-minute cold-start timebox prevents unlimited investment in hard-to-reach surfaces

### Variations
- **Verifier skill exists**: zero cold-start cost, surface-specific knowledge
- **Run skill only**: low cold-start cost, generic launch instructions
- **Cold start**: up to 15-minute investment, then BLOCKED if stuck
- **No runtime surface** (docs-only, type declarations): immediate BLOCKED — no investment at all
- **"Wander" phase**: after confirming the claim, adversarial probing extends runtime investment based on risk judgment

## Cross-References

### Relies On Assumptions
- CI has reliably run tests before verification is invoked — test results are already known
- Integration failures at seams are the high-value failure mode, not unit-level failures
- The application surface is reachable (or explicitly not, justifying BLOCKED)
- 15 minutes is an appropriate upper bound for cold-start investment

### Protected By Interceptions
- Explicit "don't run tests" prohibition prevents the agent from substituting CI replication for verification
- Plan self-check intercepts planned CI reruns before execution
- "When in doubt, FAIL" intercepts rationalization of ambiguous output as PASS
- "False PASS ships broken code; false FAIL costs one more human look" makes the asymmetric cost explicit to prevent motivated reasoning

### Composes With Patterns
- Handle hierarchy (verifier/run skill as amortized investment in reusable surface knowledge)
- Adversarial testing (wander phase extends runtime investment for high-risk changes)
- Parallelization investment (build step can run while other setup proceeds)

### Instances Across Frameworks
- **BMAD**: Verify-before-claim pattern requires running the actual app but does not explicitly prohibit test-based evidence as strongly
- Claude Code is distinctive in explicitly prohibiting CI-equivalent verification and defining BLOCKED as a legitimate verdict rather than a failure state

## Economic Attributes
- **Cost Tier**: medium to high (requires building and running the application, not just reading or testing; cold-start path can take up to 15 minutes; adversarial probing adds unbounded time)
- **When to Skip**: Docs-only changes, type declarations with no behavioral emit, build config changes with no behavioral diff → issue BLOCKED immediately. CI has already run tests → do not run them again regardless of skip conditions.
- **Tradeoff**: Gained: high-confidence evidence of integration correctness at the actual user-facing surface; early detection of seam failures that tests miss. Sacrificed: speed — runtime verification is slower than reading code or re-running tests. The framework's bet is that the integration bug detection rate justifies the cost.
