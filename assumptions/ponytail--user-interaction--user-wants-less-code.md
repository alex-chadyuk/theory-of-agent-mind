# Assumption: The User Wants Less Code

## Metadata
- **Framework**: Ponytail
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 1-12 (description)
- **Quote**:
> Forces the laziest solution that actually works, simplest, shortest, most minimal. [...] Use whenever the user says "ponytail", "be lazy", "lazy mode", "simplest solution", "minimal solution", "yagni", "do less", or "shortest path", and whenever they complain about over-engineering, bloat, boilerplate, or unnecessary dependencies.

### Supporting Evidence
- **File**: README.md, Lines 22 — the headline value proposition is "80-94% less code"; the whole pitch assumes less code is what the user is buying.
- **File**: skills/ponytail/SKILL.md, Lines 100 — "The shortest path to done is the right path."
- **File**: README.md, Lines 185-186 — FAQ: "Does it scale? The code you never wrote scales infinitely." Less code is framed as an unalloyed good.
- **File**: skills/ponytail/SKILL.md, Lines 47 — "Shortest working diff wins."

## The Assumption

The framework assumes the user's preference is *less code*: fewer lines, fewer dependencies, fewer files, fewer abstractions. This is not framed as one tradeoff among many — it is the framework's terminal value. The user who installs ponytail is assumed to have already decided that minimalism is desirable, and the framework's job is to enforce that preference relentlessly against the agent's over-building default.

## Why This Is an Assumption

There exist users and contexts where *more* code is desired: thorough error handling, extensive configurability, defensive layers, rich abstractions for a large team. A framework serving them would optimize for completeness or extensibility. Ponytail assumes the opposite preference is the user's, treating less-code as self-evidently good ("scales infinitely, zero bugs, zero CVEs"). It is an *opt-in* framework, which partially justifies the assumption (you install it because you want less code) — but the persistence clause and ultra mode push the preference further than a one-time request would, assuming the user wants it *sustained and intensified*, not just applied once.

## Implications

- Every metric the framework reports (LOC, deps, files, tokens) treats *lower* as *better*, unconditionally.
- The intensity dial only goes in the less-code direction (lite→full→ultra is increasing aggression toward minimalism); there is no "more thorough" setting.
- The carve-out list is the *only* counterweight — it marks the small set of places where less-code is overridden by safety, implicitly affirming less-code everywhere else.
- The framework cannot serve a user who wants more code; its answer to "I really need the 120-line cache class" is "You don't" (README FAQ).

## Dependencies and Conflicts

### Depends On
- The over-building assumption (the agent's default opposes the user's preference)
- The user opted in (installed ponytail) — partially grounding the preference

### Conflicts With
- Frameworks optimizing for completeness, configurability, or extensibility
- The carve-out list is the bounded internal exception to this assumption

### Related Patterns
- Intensity dial (one-directional, toward less)
- Deletion-over-addition rules

### Related Interceptions
- The carve-out list intercepts cases where blindly honoring "less code" would harm the user

### Theory Linkage
- Foundational to the philosophy: "the best code is the code never written" — the user is presumed to share this value, which the agent does not by default.
