# Assumption: File-Based State Is Sufficient for Cross-Session Memory

## Metadata
- **Framework**: get-shit-done
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 85-92
- **Quote**:
> All state lives in `.planning/` as human-readable Markdown and JSON. No database, no server, no external dependencies. This means:
> - State survives context resets (`/clear`)
> - State is inspectable by both humans and agents
> - State can be committed to git for team visibility

### Supporting Evidence
- **File**: docs/ARCHITECTURE.md, lines 371-419 — Full `.planning/` file system layout showing PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, config.json, phases/, research/, etc.
- **File**: agents/gsd-executor.md, lines 55-60 — Executor loads STATE.md for position, decisions, blockers
- **File**: agents/gsd-executor.md, lines 419-469 — State updates section using gsd-tools CLI to modify STATE.md

## The Assumption

GSD assumes that Markdown files and JSON on disk constitute a sufficient persistent memory system for multi-agent workflows spanning multiple sessions. All project knowledge, decisions, progress tracking, and cross-agent communication can be adequately represented in flat files. The assumption extends to claiming these files are equally useful to both humans (inspectable) and agents (parseable).

## Why This Is an Assumption

File-based state has inherent limitations: no transactional guarantees (partially written files), no query capability (must read and parse entire files), no built-in concurrency control (though GSD adds lockfile-based mutual exclusion for STATE.md). A framework could alternatively use a structured database, a vector store for semantic retrieval, or a hybrid approach. The claim that Markdown is "equally inspectable" by humans and agents glosses over the parsing complexity agents face with freeform text, and the cognitive load humans face with deeply structured YAML frontmatter.

## Implications

This assumption means GSD requires no infrastructure beyond a filesystem. It makes the framework portable and simple to install (just copy files). However, it also means agents must parse Markdown/YAML at the start of every session, consuming context tokens on structural overhead. It creates a dependency on consistent file formatting -- if an agent writes malformed Markdown, downstream agents may fail. It also means there's no semantic search over project history; agents must know which file to read.

## Dependencies and Conflicts

### Depends On
- Agents can reliably parse Markdown and YAML frontmatter
- Filesystem operations are atomic enough for the use case (mitigated by lockfiles for STATE.md)
- gsd-tools.cjs CLI provides reliable CRUD operations on state files

### Conflicts With
- Database-backed state management approaches (Taskmaster, etc.)
- Vector-store approaches for semantic memory retrieval
- Approaches that keep state in conversation history rather than external files

### Related Patterns
- STATE.md as living memory (position, decisions, blockers, metrics)
- SUMMARY.md as execution outcome record
- config.json as workflow configuration

### Related Interceptions
- gsd-tools.cjs state commands provide structured access to STATE.md
- STATE.md file locking prevents read-modify-write race conditions during parallel execution
