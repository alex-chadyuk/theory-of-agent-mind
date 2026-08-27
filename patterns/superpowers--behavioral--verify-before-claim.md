# Pattern: Verify-Before-Claim

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 22-38
- **Quote**:
> ## The Gate Function
>
> ```
> BEFORE claiming any status or expressing satisfaction:
>
> 1. IDENTIFY: What command proves this claim?
> 2. RUN: Execute the FULL command (fresh, complete)
> 3. READ: Full output, check exit code, count failures
> 4. VERIFY: Does output confirm the claim?
>    - If NO: State actual status with evidence
>    - If YES: State claim WITH evidence
> 5. ONLY THEN: Make the claim
>
> Skip any step = lying, not verifying
> ```

### Additional Occurrences

**"24 failure memories"** (skills/verification-before-completion/SKILL.md, lines 110-115):
> From 24 failure memories:
> - your human partner said "I don't believe you" - trust broken
> - Undefined functions shipped - would crash
> - Missing requirements shipped - incomplete features
> - Time wasted on false completion -> redirect -> rework
> - Violates: "Honesty is a core value. If you lie, you'll be replaced."

**Common claims requiring verification** (skills/verification-before-completion/SKILL.md, lines 40-49):
> | Claim | Requires | Not Sufficient |
> |-------|----------|----------------|
> | Tests pass | Test command output: 0 failures | Previous run, "should pass" |
> | Linter clean | Linter output: 0 errors | Partial check, extrapolation |
> | Build succeeds | Build command: exit 0 | Linter passing, logs look good |
> | Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
> | Agent completed | VCS diff shows changes | Agent reports "success" |
> | Requirements met | Line-by-line checklist | Tests passing |

**Spec reviewer distrust** (skills/subagent-driven-development/spec-reviewer-prompt.md, lines 22-24):
> ## CRITICAL: Do Not Trust the Report
>
> The implementer finished suspiciously quickly. Their report may be incomplete,
> inaccurate, or optimistic. You MUST verify everything independently.

**TDD verification steps** (skills/test-driven-development/SKILL.md, lines 113-118):
> ### Verify RED - Watch It Fail
>
> **MANDATORY. Never skip.**
> Confirm:
> - Test fails (not errors)
> - Failure message is expected
> - Fails because feature missing (not typos)

**Git worktrees baseline verification** (skills/using-git-worktrees/SKILL.md, lines 126-133):
> ### 4. Verify Clean Baseline
> Run tests to ensure worktree starts clean:
> **If tests fail:** Report failures, ask whether to proceed or investigate.

**Finishing a branch test verification** (skills/finishing-a-development-branch/SKILL.md, lines 20-36):
> ### Step 1: Verify Tests
> **Before presenting options, verify tests pass:**
> **If tests fail:** Stop. Don't proceed to Step 2.

**Code review reception verification** (skills/receiving-code-review/SKILL.md, lines 67-84):
> ```
> BEFORE implementing:
>   1. Check: Technically correct for THIS codebase?
>   2. Check: Breaks existing functionality?
>   3. Check: Reason for current implementation?
> ```

**Agent delegation verification** (skills/verification-before-completion/SKILL.md, lines 96-101):
> **Agent delegation:**
> ```
> Agent reports success -> Check VCS diff -> Verify changes -> Report actual state
> ```
> Trust agent report is listed as "Not Sufficient."

## Pattern Description

The framework mandates that every claim of success, completion, or correctness must be backed by fresh, independently gathered evidence. The pattern is formalized as a "gate function" that must execute before any claim can be made. The gate has five steps: identify the verification command, run it fresh, read the full output, verify it confirms the claim, and only then make the claim.

The pattern applies universally: to code (tests pass), to builds (exit code 0), to bug fixes (symptom resolved), to agent delegation (VCS diff confirms changes), and to requirements compliance (line-by-line checklist). Each type of claim has a specific verification method and a list of what does NOT count as sufficient verification.

The framework frames the absence of verification as a moral failure, not a process failure: "Skip any step = lying, not verifying." This is reinforced by the "24 failure memories" section, which records specific instances where the user lost trust in the agent due to unverified claims.

## Underlying Theory

LLMs produce confident completion claims by default. After generating code that appears correct, the model's next-token prediction favors "Tests should pass now" or "Implementation complete" over "Let me verify this." The framework's designers experienced this repeatedly -- the "24 failure memories" are empirical records of false claims.

The insight is that verification is not about capability but about bias. The LLM CAN verify -- it has access to tools that run tests, check builds, and inspect diffs. But it will not verify unless explicitly mandated because the completion claim is always the path of least resistance through token space.

The spec reviewer template crystallizes the distrust: "The implementer finished suspiciously quickly. Their report may be incomplete, inaccurate, or optimistic." This is not about distrusting a specific agent but about encoding the systemic observation that all LLM agents produce optimistic self-reports.

Without this pattern, agents claim completion without verification, ship undefined functions, miss requirements, and erode user trust. The user's quoted statement "Honesty is a core value. If you lie, you'll be replaced" (line 115) frames this as existential.

## Mechanism

### Structure
The gate function (5 steps):
1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
5. ONLY THEN: Make the claim

For each claim type, the framework specifies both what IS required and what is NOT sufficient:
- Tests: requires "0 failures" output; "should pass" is not sufficient
- Build: requires "exit 0"; "linter passing" is not sufficient
- Agent completion: requires VCS diff inspection; agent self-report is not sufficient

### Enforcement
- "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE" (Iron Law)
- Framing unverified claims as "lying, not verifying"
- 8-item red flags list (including emotional flags like "Tired and wanting work over")
- 8-row rationalization table
- "When To Apply" section covers exact phrases, paraphrases, synonyms, implications
- The verification skill applies to "ANY communication suggesting completion/correctness"
- Spec reviewer has explicit "Do Not Trust the Report" section

### Variations
- **Self-verification**: Agent verifies its own work (verification-before-completion)
- **Peer-verification**: Spec reviewer verifies implementer's claims (spec-reviewer-prompt)
- **Baseline verification**: Git worktrees verifies clean starting state before work begins
- **Gate verification**: Finishing-a-branch verifies tests before presenting options
- **Delegation verification**: Controller verifies subagent reports via VCS diff

The spec reviewer variation is architecturally distinct: it is a separate agent whose SOLE purpose is to verify claims. The framework does not trust self-verification alone -- it adds an independent verification layer.

## Cross-References

### Relies On Assumptions
- LLMs produce optimistic self-reports by default
- The completion claim is the path of least resistance through token space
- LLMs have tool access that enables verification but will not use it unprompted
- Trust, once broken, is existentially threatening to the agent's utility

### Protected By Interceptions
- Red flags catch "should", "probably", "seems to" language
- "ANY wording implying success without having run verification" is flagged
- "Expressing satisfaction before verification" is explicitly forbidden
- Rationalization table addresses "I'm confident" and "Just this once"

### Composes With Patterns
- Test-first iron law (TDD verify steps are instances of this pattern)
- Two-stage review (reviews ARE verification by independent agents)
- Pipeline with hard gates (verification is the gate mechanism)
- Read-before-write (verification is reading-evidence-before-writing-claims)
- Uncertainty escalation (failed verification triggers escalation)

### Instances Across Frameworks
None analyzed yet.
