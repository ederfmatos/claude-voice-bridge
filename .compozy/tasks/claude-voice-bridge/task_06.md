---
status: pending
title: Update pyproject.toml dependencies
type: chore
complexity: low
dependencies:
  - task_02
  - task_03
---

# Task 6: Update pyproject.toml dependencies

## Overview
Updates the forked project's `pyproject.toml` to declare `faster-whisper` and a Piper Python binding as dependencies, reflecting what task_02 and task_03 actually import, and confirms the dependency set installs cleanly with `uv sync`. This is a small, isolated packaging task that finalizes the dependency surface after the two modules are implemented.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST add `faster-whisper` to `[project].dependencies` in `pyproject.toml`, matching the version actually used and tested in task_02
- MUST add the Piper Python binding/package actually used in task_03 to `[project].dependencies`, resolving the packaging choice noted as an open item in TechSpec "Known Risks"
- MUST confirm `uv sync` installs the full dependency set cleanly on a fresh checkout
- MUST NOT remove `httpx` from dependencies, since it remains used elsewhere in CCBot (e.g., Telegram-related or other HTTP needs) — only its use for OpenAI transcription is removed (task_02)
- SHOULD keep dependency versions unpinned beyond what's needed for reproducibility, consistent with this project's dependency policy of using latest stable versions
</requirements>

## Subtasks
- [ ] 6.1 Add `faster-whisper` to `pyproject.toml` dependencies
- [ ] 6.2 Add the chosen Piper Python package to `pyproject.toml` dependencies
- [ ] 6.3 Run `uv sync` on a fresh checkout/clean environment and confirm it installs without errors
- [ ] 6.4 Confirm no unused dependencies remain (e.g., any OpenAI SDK dependency that was never actually used, if present)
- [ ] 6.5 Re-run the full test suite (unit + integration) after the dependency update to confirm nothing broke

## Implementation Details
See TechSpec "Impact Analysis" table row for `pyproject.toml`, and "Known Risks" for the note on confirming the exact Piper package during implementation (resolved concretely by task_03; this task formalizes it in the dependency manifest).

### Relevant Files
- `pyproject.toml` (in the forked repo) — the modification target for this task

### Dependent Files
- `src/ccbot/transcribe.py` (task_02) — its `faster-whisper` import must match the declared dependency
- `src/ccbot/tts.py` (task_03) — its Piper import must match the declared dependency

### Related ADRs
- No ADR directly governs dependency declaration; implements infrastructure decisions from ADR-001 and ADR-002.

## Deliverables
- Updated `pyproject.toml` with `faster-whisper` and the Piper package declared
- Confirmation that `uv sync` succeeds on a clean checkout
- Unit tests with 80%+ coverage **(REQUIRED — for this task, coverage applies to any packaging-validation script/test added; see Tests section)**

## Tests
- Unit tests:
  - [ ] N/A in the traditional sense — this task is validated primarily via successful dependency installation, not new application logic
- Integration tests:
  - [ ] Fresh `uv sync` on a clean clone/environment completes without dependency resolution errors
  - [ ] Full existing test suite (unit + integration from task_02, task_03, task_04, task_05) still passes after the dependency update
- Test coverage target: >=80% (of any new code in this task; none expected beyond configuration)
- All tests must pass

## Success Criteria
- All tests passing (existing suite, post-dependency-update)
- `uv sync` succeeds cleanly on a fresh checkout
- `pyproject.toml` accurately reflects every import used by `transcribe.py` and `tts.py`
