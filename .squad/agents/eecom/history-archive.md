# EECOM — Archived Learnings

This file preserves older learnings from EECOM's history.md. Recent learnings remain in history.md.

## Archive Summary

**Entries archived:** Pre-March 8, 2026 (when "Team update" entries became regular)

Key historical contexts from earlier development:
- Loop command fixes and streaming patterns
- archiveDecisions() count-based fallback
- Init scaffolding and stderr handling
- CLI version subcommand patterns
- Privacy scrub and upgrade edge cases
- Rate limiting UX foundations
- CLI architecture patterns
- ESM runtime patches and lazy imports
- Packaging, smoke tests, and v0.8.24 release

These learnings established foundational patterns for CLI reliability, packaging distribution, cross-platform compatibility, and error handling. Preserved for future context when similar patterns emerge.

---

## Preserved Sections

### Loop command patterns
- Second-round review fixes (#767)
- Streaming output and worktree CWD handling
- Template deduplication via readFileSync

### Decision archival patterns
- archiveDecisions() count-based fallback (#626)
- Age-based and count-based entry preservation

### Init and error handling
- Casting dir + no-remote stderr (#579)
- Stdio piping for git command error suppression

### CLI command routing
- CLI Version Subcommand Pattern (2026-03-23 Release Incident)
- CLI entry point architecture and wiring tests

### File system and permission handling
- Privacy scrub messaging + EPERM + gitignore parent coverage (#549)

### Test patterns
- Named import verification for fs functions
- Mock filesystem access in tests

### Packaging and distribution
- npm pack smoke test strategy
- v0.8.24 release readiness audit
- Cross-platform filename and config fixes (#348, #356)

### Integration patterns
- CastingEngine CLI Integration (#342)
- PR #427 cross-fork rebase and worktree management

