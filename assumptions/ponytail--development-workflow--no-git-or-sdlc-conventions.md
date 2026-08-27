# Assumption: No Branching, Commit, or Git/SDLC Conventions Are Assumed (Informative Absence)

## Metadata
- **Framework**: Ponytail
- **Category**: development-workflow
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: (whole framework — structural absence)
- **Lines**: n/a
- **Quote**:
> [No git workflow, branching policy, commit-message convention, PR process, or SDLC stage appears anywhere in the agent ruleset (SKILL.md, AGENTS.md) or the skills (review/audit/debt/help).]

### Supporting Evidence
- **File**: skills/ponytail-debt/SKILL.md, Lines 32-33 — git is mentioned only as an *optional* enrichment of the debt ledger: "Want an owner per row too? add `git blame -L<line>,<line>`." Git is a tool the skill may use, not a workflow it imposes.
- **File**: skills/ponytail/SKILL.md, Lines 96-100 — the "Boundaries" section governs *what you build and mode persistence*, not how work is committed or branched.
- **File**: frameworks/ponytail.md, Lines 14-15 — "It is not an SDLC orchestrator: it adds no phases, gates, or workflow stages."
- The only git in the *repo's own* CI (`.github/workflows/test.yml`) is for the framework's drift-guard, not a convention imposed on users.

## The Assumption

By conspicuous absence, ponytail assumes that branching strategy, commit conventions, PR process, and SDLC stages are *out of scope* — not the framework's concern. It governs the *shape of the code produced*, and is silent on how that code is versioned, reviewed-via-PR, branched, or shipped. The agent is assumed to operate within whatever git/process discipline the host environment already has; ponytail neither imposes nor assumes one.

## Why This Is an Assumption

This is a strongly informative absence relative to SDLC/orchestration frameworks in the KB, which typically encode branch policies, commit-message formats, and PR gates. Ponytail's silence is a deliberate scope decision: it is a *constraint on output*, not a *process*, so it has no opinion on version control. A framework that believed code-shape and delivery-process were inseparable would bundle git conventions with the minimalism rules. Ponytail bets they are orthogonal — you can apply its minimalism inside any git workflow — and that bundling process would (a) violate its zero-config / minimal-footprint stance and (b) make it less portable across the 13 hosts and their varied team conventions.

## Implications

- The framework composes cleanly with any existing git/SDLC setup; it adds no version-control burden.
- A team relying on ponytail for *process* discipline gets none — they must supply their own.
- This sharpens ponytail's identity as the polar opposite of SDLC frameworks: same domain (software delivery), inverse intervention (constrain the artifact, ignore the process).
- The debt ledger's optional `git blame` use shows the framework will *consume* git when convenient but never *prescribe* it.

## Dependencies and Conflicts

### Depends On
- The code-first deliverable assumption (the artifact, not the process, is the concern)
- The host/team supplies its own version-control discipline

### Conflicts With
- SDLC/orchestration frameworks that encode branch/commit/PR conventions as core
- Any assumption that artifact-shape and delivery-process must be co-designed

### Related Patterns
- Constraint-not-process identity (the framework adds a rule, not a workflow)
- Thin-adapter portability (no process to port, only rules)

### Related Interceptions
- None — the absence is the point; there is no interception protecting a convention that doesn't exist

### Theory Linkage
- Confirms ponytail has *no theory of delivery stages*, only a theory of per-unit code output — distinguishing it sharply from process frameworks in cross-framework synthesis.
