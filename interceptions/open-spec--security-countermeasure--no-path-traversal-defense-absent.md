# Interception (Notable Absence): No Path Traversal Defense in CLI

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: security-countermeasure (absence)
- **Target Failure Mode**: Path traversal via user-supplied identifiers — change folder names, schema names, artifact identifiers, and other CLI inputs flow through to filesystem operations without explicit traversal-sanitization; an adversarial input like `../../etc/passwd` or `..\\..\\Windows\\System32` could potentially read or write outside the project root
- **Delivery Mechanism**: ABSENT — no explicit path traversal validation observed in `init.ts`, `change.ts`, or related CLI command handlers
- **Date Cataloged**: 2026-05-07

## Source Evidence

### What's Missing

A scan of the CLI command handlers — particularly `src/cli/commands/init.ts`, `src/cli/commands/change.ts`, and the change-folder-creation logic — reveals **no explicit checks** of the form:
- `if (changeName.includes('..')) reject(...)`
- `if (path.resolve(...).startsWith(projectRoot)) ... else reject(...)`
- `if (!isValidIdentifier(changeName)) reject(...)`
- `path.normalize` followed by a "stays-within-root" assertion.

Change folder names are composed via string concatenation: `path.join(projectRoot, 'openspec', 'changes', changeName, ...)` — and `path.join` does not protect against traversal in the segment values.

### How User Input Reaches the Filesystem

The CLI exposes several user-supplied identifiers that flow to filesystem paths:

1. **`openspec change new <name>`** → `name` becomes the directory under `openspec/changes/`.
2. **`openspec instructions <artifact-id> --change <name>`** → `name` is used to locate the change directory; `artifact-id` is used to select schema entries.
3. **`openspec status --change <name>`** → similar lookup.
4. **`--schema <name>`** → schema name resolved against project/user/built-in directories via `resolver.ts`.
5. **`.openspec.yaml` `schema:` field** → schema reference inside change metadata.

### Implicit Mitigations

There are *implicit* mitigations that may partially protect against traversal:

1. **Schema validation on artifact IDs**: artifact IDs (`proposal`, `design`, `requirements`, `tasks`) are matched against schema-defined identifiers; arbitrary strings won't resolve.
2. **`path.join` semantics on most platforms**: `path.join` doesn't auto-resolve `..`; the path *contains* `..` literally and would only resolve on a subsequent `path.resolve`.
3. **File-existence checks**: many code paths check that the target directory/file exists; nonsensical traversal paths often won't exist and will fail.
4. **YAML schema validation**: the `name` field in some artifacts is constrained by schema patterns.

But none of these are *explicit* path-traversal defenses.

## The Interception

### Trigger
N/A — no interception fires on traversal patterns.

### Redirect
N/A.

### Mechanism
N/A.

### What Would Be There If Present

A typical path-traversal defense would include:

1. **Identifier validation**: regex constraint on change names (e.g., `^[a-z0-9][a-z0-9-]*$`).
2. **Path normalization + containment check**: after computing the target path, assert `path.resolve(target).startsWith(path.resolve(projectRoot))`.
3. **Reserved-name denylist**: reject `..`, `.`, names containing path separators, drive letters, etc.
4. **Symlink resolution**: ensure the resolved path stays within bounds even after symlink expansion.
5. **Schema-side declaration**: artifact IDs and schema names declared in code as enums or finite sets, not free strings.

None are explicitly present.

## Failure Mode Analysis

### What Goes Wrong Without This

**Concrete attack scenarios**:

1. **Direct CLI invocation by adversary**: a script that runs `openspec change new "../../../tmp/pwned"` — does the framework create a directory in `/tmp`? If the agent invokes this on behalf of a user without scrutinizing the name, the agent has been weaponized into a filesystem actor.

2. **`.openspec.yaml` schema reference**: a malicious `.openspec.yaml` includes `schema: ../../../etc/openspec` — does the resolver follow the reference outside the project root?

3. **Symlink-based escape**: an attacker plants a symlink in `openspec/changes/` pointing to `/etc/`. CLI operations on that change traverse the symlink.

4. **Contributor-supplied change name**: a PR proposes a change with name `legitimate-feature/../../../sensitive-path` — most code paths would fail at folder-creation, but file-listing or status code paths might process the path.

5. **Cross-platform inconsistency**: `\\` on Windows, `/` on Unix; a name that's safe on one platform may traverse on another.

### How Common Is This Failure

Path traversal is a long-standing class of vulnerability (CWE-22). Tools that compose user input into paths without sanitization frequently have at least one traversal vulnerability discovered over time.

That said, the actual threat surface depends on:
- **Who runs the CLI**: if always the user, traversal is mostly self-injury (the user can already write to their own filesystem).
- **Whether the agent invokes commands with adversary-controlled inputs**: in agent-driven workflows, this is more concerning.
- **Whether contributor-supplied content can drive CLI invocations**: in CI or autonomous-agent workflows, this is most concerning.

### Why the Absence?

Plausible explanations:

1. **Threat model assumes user-as-operator**: if only a trusted user invokes the CLI, path traversal is self-inflicted. OpenSpec's primary use case (a developer running CLI on their own machine) fits this model.

2. **`path.join` semantics give partial protection**: literal `..` in segments doesn't escape on `path.join` alone (unless followed by `path.resolve`).

3. **File-existence checks bound damage**: most CLI commands check existence; nonsensical paths fail.

4. **Effort vs threat**: explicit traversal validation is a small amount of code but adds maintenance burden; if the threat model doesn't warrant it, it's omitted.

5. **Missed concern**: the absence may simply not have been considered.

### Model Specificity

N/A — this is a substrate concern. However, agentic frameworks magnify the risk: an agent executing OpenSpec CLI commands on behalf of a user, with input from external sources (issue trackers, PRs), could be tricked into traversal in ways a human user wouldn't be.

## Layering

### Layer Depth
N/A — absence.

### Related Interceptions
- `open-spec--security-countermeasure--no-prompt-injection-defense-absent` — adjacent absence; both reflect a "trust the user, trust committed content" threat model.
- `open-spec--security-countermeasure--detection-then-confirm-migration` — different domain (file deletion); demonstrates the framework *does* defend filesystem actions in some places, just not against path-traversal in path-construction.

### Guards Pattern (Absent)
Would guard the *project-root-containment* pattern: filesystem actions stay within the project root.

### Based On (Absent) Assumption
- The user is trusted (CLI is invoked by humans on their own machines).
- Committed content is trusted (`.openspec.yaml` references are honest).
- `path.join` semantics provide sufficient implicit protection.
- Agent-driven workflows operate within the same trust scope as direct user invocation.

## Effectiveness

### Evidence of Effectiveness
N/A.

### Potential Weaknesses (of the Absence)
- Cross-platform inconsistency may produce traversal on some platforms.
- Symlink resolution is not bounded.
- Agent-driven workflows magnify the impact (an agent following instructions from a malicious source could be tricked into traversal-via-CLI).
- CI environments running OpenSpec on contributor-supplied content are exposed.

### Comparable Approaches
- **Spec Kit**: similar absence in path handling.
- **Claude Code**: path operations are gated by host file-access controls; not framework-level traversal validation.
- **BMAD**: agent file-loading is similar.
- **Cursor**: host-level controls.

OpenSpec is **not unusual** in lacking explicit path traversal validation. The absence is worth noting because OpenSpec's reliance on user-supplied change names + schema references creates more surface than frameworks with fixed paths.

## Note for Downstream Agents

If a future framework analysis adds path-traversal validation (e.g., a centralized `validateProjectPath()` helper), this entry should be revisited. The `change.ts` change-creation flow is the highest-leverage place to add a defense — that's where user input first becomes a path.

For cross-framework comparison: most agentic-development frameworks share this absence; documenting it for OpenSpec contributes to the cumulative observation that the security threat model in this category of tools is consistently "user-as-operator, committed-content-as-trusted."
