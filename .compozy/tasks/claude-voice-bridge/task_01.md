---
status: pending
title: Fork CCBot and set up development environment
type: infra
complexity: low
---

# Task 1: Fork CCBot and set up development environment

## Overview
This task establishes the foundation for all subsequent work: a GitHub fork of six-ddc/ccbot with an `upstream` remote configured for future merges, and a working local development environment. Every other task in this project depends on having this fork cloned and runnable.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST create a fork of https://github.com/six-ddc/ccbot under the user's GitHub account
- MUST clone the fork into this project's working directory (or a dedicated location referenced by this project)
- CRITICAL: `ccbot/` MUST end up as a normal tracked directory of this repository — plain files committed directly, NOT a git submodule and NOT a bare gitlink entry. After cloning, remove the nested `ccbot/.git` directory before staging so `git add ccbot` adds real file contents (verify with `git ls-tree HEAD -- ccbot | head` showing regular blob/tree entries, not a `160000` commit/gitlink entry, and confirm no `.gitmodules` file was created). A nested repo or submodule breaks this project's task-runner tooling, which manages work in git worktrees and cannot move/remove a worktree containing a nested repository.
- MUST configure a git remote named `upstream` pointing at the original six-ddc/ccbot repository, per ADR-002's fork strategy
- MUST install project dependencies using `uv sync` (per CCBot's existing `pyproject.toml` / `uv` toolchain) and confirm the existing test suite runs
- MUST verify the unmodified bot can start locally (config with a real or placeholder Telegram bot token) before any code changes begin
</requirements>

## Subtasks
- [ ] 1.1 Fork the CCBot repository on GitHub
- [ ] 1.2 Clone the fork locally, remove its nested `.git`, and add the `upstream` remote in the outer repo's context (regular tracked files only — no submodule/gitlink)
- [ ] 1.3 Install dependencies with `uv sync` and confirm `pytest` runs the existing test suite successfully
- [ ] 1.4 Configure a minimal `~/.ccbot/.env` and confirm the unmodified bot starts without errors
- [ ] 1.5 Document the fork URL, upstream remote, and setup steps in this project's README

## Implementation Details
No application code changes in this task — it is purely environment setup. See TechSpec "Development Sequencing → Build Order" step 1 and ADR-002 for the fork/remote strategy rationale.

### Relevant Files
- `pyproject.toml` (in the forked repo) — confirms the `uv`-based dependency and test tooling this project inherits
- New: this project's top-level `README.md` — document fork location and setup steps for future reference

### Dependent Files
- All subsequent tasks depend on the forked repository existing and being runnable locally.

### Related ADRs
- [ADR-002: In-process local Whisper and Piper TTS via asyncio.to_thread](adrs/adr-002.md) — Establishes the fork-and-isolate-changes strategy this task sets up.

## Deliverables
- A working GitHub fork with `origin` (fork) and `upstream` (six-ddc/ccbot) remotes configured
- Local dev environment where `uv sync` succeeds and the existing CCBot test suite passes unmodified
- README section documenting the fork URL and setup steps
- Unit tests: N/A (no application code changes in this task — existing CCBot test suite serves as the verification baseline)

## Tests
- Unit tests:
  - [x] N/A for this task — verified via the existing CCBot test suite passing as-is after clone
- Integration tests:
  - [x] Bot process starts locally with a minimal `.env` and connects to the Telegram Bot API without crashing
- Test coverage target: N/A (no new code)
- All tests must pass (existing CCBot suite, unmodified)

## Success Criteria
- Existing CCBot test suite passes unmodified after fork and clone
- `upstream` remote is correctly configured and `git fetch upstream` succeeds
- Bot starts locally without errors
- README documents fork location and setup steps
