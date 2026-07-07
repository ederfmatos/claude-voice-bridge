---
status: pending
title: Add STT/TTS configuration fields
type: chore
complexity: low
dependencies:
  - task_02
  - task_03
---

# Task 5: Add STT/TTS configuration fields

## Overview
Extends CCBot's existing environment-based configuration (`config.py` / `.env`) with the new fields needed by the local Whisper and Piper modules, and removes reliance on the now-unused OpenAI transcription configuration. This task depends on task_02 and task_03 because it must match the exact config field names those modules expect.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST add a `WHISPER_MODEL` config field (default `"small"`), read by the rewritten `transcribe.py` from task_02
- MUST add a `PIPER_VOICE_PATH` config field (no default — must be explicitly configured, since it's a local file path to a downloaded voice model), read by `tts.py` from task_03
- MUST add a `TTS_MAX_CHARS` config field (default `800`), read by `tts.py`'s `prepare_text_for_speech` from task_03
- MUST remove or clearly mark deprecated the `OPENAI_API_KEY` / `OPENAI_BASE_URL` fields that were required for the old transcription implementation, since they are no longer used
- MUST update the `.env` template/example and README configuration table to reflect the new fields, following the existing table format documented in CCBot's README
</requirements>

## Subtasks
- [ ] 5.1 Add `WHISPER_MODEL`, `PIPER_VOICE_PATH`, `TTS_MAX_CHARS` fields to `src/ccbot/config.py`
- [ ] 5.2 Remove or deprecate the `OPENAI_API_KEY`/`OPENAI_BASE_URL` fields no longer needed for transcription
- [ ] 5.3 Update `transcribe.py` (task_02) and `tts.py` (task_03) to read the new fields instead of any hardcoded defaults used during their initial implementation
- [ ] 5.4 Update the `.env` example/template and README configuration table with the new fields and their defaults
- [ ] 5.5 Write a test confirming config loads correctly with defaults when optional fields are unset, and fails clearly if `PIPER_VOICE_PATH` is required but missing

## Implementation Details
See TechSpec "Impact Analysis" table row for `config.py` for the exact fields to add and remove.

### Relevant Files
- `src/ccbot/config.py` — the CCBot configuration module (currently reads `TELEGRAM_BOT_TOKEN`, `ALLOWED_USERS`, `OPENAI_API_KEY`, etc. from environment) is the primary modification target
- `README.md` (in the fork) — configuration table documenting all environment variables needs updating

### Dependent Files
- `src/ccbot/transcribe.py` (task_02) — must be updated to read `WHISPER_MODEL` from config instead of any placeholder default
- `src/ccbot/tts.py` (task_03) — must be updated to read `PIPER_VOICE_PATH` and `TTS_MAX_CHARS` from config instead of any placeholder defaults

### Related ADRs
- [ADR-001: Fork CCBot and replace cloud voice transcription with local Whisper](adrs/adr-001.md) — Motivates removing the OpenAI-specific config fields.

## Deliverables
- Updated `src/ccbot/config.py` with the three new fields and removal/deprecation of unused OpenAI fields
- Updated `.env` template and README configuration table
- Unit tests with 80%+ coverage **(REQUIRED)**

## Tests
- Unit tests:
  - [ ] `WHISPER_MODEL` defaults to `"small"` when unset in the environment
  - [ ] `TTS_MAX_CHARS` defaults to `800` when unset in the environment
  - [ ] `PIPER_VOICE_PATH` is read correctly when set in the environment
  - [ ] Config loading does not fail or reference the removed `OPENAI_API_KEY` field for transcription purposes
- Integration tests:
  - [ ] Full config load from a sample `.env` file containing all new fields succeeds and produces the expected values
- Test coverage target: >=80%
- All tests must pass

## Success Criteria
- All tests passing
- Test coverage >=80%
- `transcribe.py` and `tts.py` read their configuration exclusively through `config.py`, with no hardcoded values remaining
- README and `.env` template accurately reflect all required and optional configuration
