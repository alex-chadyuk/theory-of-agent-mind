# Assumption: The Target User Is Specifically Someone Overwhelmed by Heavyweight Spec Frameworks

## Metadata
- **Framework**: OpenSpec
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 134-140
- **Quote**:
> ### How we compare
>
> **vs. [Spec Kit](https://github.com/github/spec-kit)** (GitHub) — Thorough but heavyweight. Rigid phase gates, lots of Markdown, Python setup. OpenSpec is lighter and lets you iterate freely.
>
> **vs. [Kiro](https://kiro.dev)** (AWS) — Powerful but you're locked into their IDE and limited to Claude models. OpenSpec works with the tools you already use.
>
> **vs. nothing** — AI coding without specs means vague prompts and unpredictable results. OpenSpec brings predictability without the ceremony.

### Supporting Evidence
- **File**: README.md, lines 28-34 — the four-line philosophy declaration starts with "fluid not rigid · iterative not waterfall · easy not complex".
- **File**: docs/concepts.md, lines 5-24 — "OpenSpec is built around four principles" expanded: "Easy not complex. Some spec frameworks require extensive setup, rigid formats, or heavyweight processes. OpenSpec stays out of your way. Initialize in seconds, start working immediately, customize only if you need to."
- **File**: src/core/profiles.ts, line 14 — `CORE_WORKFLOWS = ['propose', 'explore', 'apply', 'sync', 'archive']` — the default install ships only 5 of 11 workflows. The 6 advanced workflows require explicit opt-in. This is a structural compromise toward "lightweight by default".
- **File**: README.md, line 99 — "If you want the expanded workflow ... select it with `openspec config profile` and apply with `openspec update`." Frames advanced features as opt-in for users who want more, not gates removed for users who can handle them.
- **File**: openspec/specs/openspec-conventions/spec.md, lines 28-37 — "Progressive Rigor" requirement: "OpenSpec conventions SHALL keep specs lightweight by default and scale rigor only when risk or coordination complexity demands it."

## The Assumption

OpenSpec assumes the gap in the agentic-spec ecosystem is not capability (Spec Kit and Kiro have plenty) but *ceremony fatigue*: users have tried Spec Kit's phase gates and Kiro's IDE lock-in, found them too heavy, and need a lighter alternative that still adds predictability over "vibe coding". The marketing copy treats these competitors as known quantities to compare against, implying the target reader has already encountered them. The "core" profile's restriction to 5 of 11 workflows operationalizes the assumption: the framework's default state is *less than* what it could ship.

## Why This Is an Assumption

A framework with a different user model would either: (a) target the spec-curious greenfield user who has *not* tried alternatives ("introduce specs without overhead"), (b) target the heavyweight-shop user who needs to migrate enterprise workflows into AI-driven flow, or (c) avoid competitive comparison entirely (the way Claude Code's documentation does). OpenSpec's specific framing — "Thorough but heavyweight", "Rigid phase gates", "lots of Markdown", "Python setup" — is empirical and pointed: these are documented complaints about Spec Kit, not generic criticism. The framing implies the target user has tried Spec Kit and bounced.

## Implications

(1) **Default-light, opt-in-heavy.** The profile system institutionalizes "ceremony is opt-in." A user who never runs `openspec config profile` never sees `verify`, `bulk-archive`, `onboard`, `new-change`, `continue-change`, `ff-change`. (2) **The marketing tone influences prompt design.** Workflow templates use friendly language ("Just keep talking", "no pressure to formalize", "thinking partner") rather than imperatives. Compare BMAD's "<critical>NEVER mark a task complete...</critical>" tone — same audience would not love both. (3) **The "Progressive Rigor" convention is recursive.** OpenSpec's own dogfood specs (`openspec-conventions/spec.md`) encode the same principle: "scale rigor only when risk or coordination complexity demands it." The framework's authors built it the way they want users to author with it. (4) **Verify being non-blocking** is consistent with this user model: heavyweight users would expect a CRITICAL gate; OpenSpec's user is assumed to want a hint, not a block. (5) **The competitive framing creates social proof.** "We're the lighter alternative to Spec Kit" implicitly reassures users who have already rejected Spec Kit — a Cialdini-style commitment-and-consistency lever.

## Dependencies and Conflicts

### Depends On
- The target user has tried (or at least heard of) Spec Kit and Kiro and formed opinions.
- "Lightweight" is read as a virtue rather than as "missing features".
- The user trusts the framework to scale up via opt-in when they need more rigor.

### Conflicts With
- spec-kit's `spec-kit--user-interaction--*` assumptions which target a more governance-oriented user.
- BMAD's exhaustive-by-default model.
- Frameworks that target users new to AI-coding tools (OpenSpec's framing assumes prior experience with at least one alternative).

### Related Patterns
- Default-minimal-with-opt-in-expansion (profile system)
- Competitive-comparison-as-positioning (README.md "How we compare")
- Progressive Rigor (openspec-conventions/spec.md)

### Related Interceptions
- The "core" profile's exclusion of `verify`, `bulk-archive`, etc. functions as an anti-overwhelm interception: keep new users away from the most reasoning-intensive features.
- Onboard.ts's "Time: ~15-20 minutes" promise (line 60) is itself a soft interception — anchoring expectations of how long this should take.

### Theory Linkage
- Connects to a Specification Theory toward `collaborative-discovery` ("update any artifact anytime") rather than `formal-translation`.
- Reinforces a Compliance Theory blending `persuasion-based` (friendly tone, lighter framing) with structural defense (no phase gates).
- Supports a Novelty Theory toward `adaptive-treatment`: simple changes get the simple flow; rigor is opt-in for hard ones.
