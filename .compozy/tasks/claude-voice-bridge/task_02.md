---
status: pending
title: Rewrite transcribe.py with local faster-whisper
type: backend
complexity: medium
dependencies:
  - task_01
---

# Task 2: Rewrite transcribe.py with local faster-whisper

## Overview
Replaces CCBot's OpenAI-based voice transcription with a local, free `faster-whisper` implementation, removing the paid API dependency per ADR-001. The new implementation must preserve the existing async function signature so the rest of the bot (which calls `transcribe_voice`) requires no changes.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST replace the OpenAI HTTP-based implementation in `src/ccbot/transcribe.py` with a `faster-whisper` `WhisperModel`-based implementation
- MUST load the Whisper model once at process startup (lazy singleton, mirroring the existing `_get_client()` pattern) rather than per-request
- MUST use the `small` model by default, per PRD's speed-priority decision, configurable via `WHISPER_MODEL` (added in task_05)
- MUST preserve the existing public signature `async def transcribe_voice(ogg_data: bytes) -> str`, so callers in `bot.py` require no changes
- MUST run the blocking `model.transcribe(...)` call via `asyncio.to_thread`, per ADR-002, to avoid blocking the event loop
- MUST raise `ValueError` when the model returns an empty transcription, matching the existing error contract
- MUST remove the `httpx`-based OpenAI call and the associated `close_client()` HTTP-client lifecycle (replace with whatever cleanup, if any, the chosen Whisper implementation requires)
</requirements>

## Subtasks
- [ ] 2.1 Replace the OpenAI transcription call with a `faster-whisper` `WhisperModel` singleton loader
- [ ] 2.2 Implement OGG-to-audio-array decoding required as input to `faster-whisper` (confirm exact input format expected by the library)
- [ ] 2.3 Wrap the blocking transcription call in `asyncio.to_thread`
- [ ] 2.4 Preserve the `ValueError` empty-transcription contract
- [ ] 2.5 Write unit tests covering successful transcription and the empty-result error path

## Implementation Details
See TechSpec "Implementation Design → Core Interfaces" for the exact `transcribe_voice` signature to preserve, and "Development Sequencing → Build Order" step 2. See ADR-002 for the `asyncio.to_thread` concurrency rationale.

### Relevant Files
- `src/ccbot/transcribe.py` — full rewrite target; currently implements OpenAI-based transcription via `httpx`
- `src/ccbot/config.py` — will need a `WHISPER_MODEL` field read by this module (added in task_05; this task can reference a hardcoded default until task_05 lands, or coordinate field naming with task_05)

### Dependent Files
- `src/ccbot/bot.py` — imports and calls `transcribe_voice`; no changes needed here since the signature is preserved
- `tests/` (existing CCBot test directory) — add new test file for the rewritten module, replacing/removing tests that covered the OpenAI-specific behavior

### Related ADRs
- [ADR-001: Fork CCBot and replace cloud voice transcription with local Whisper](adrs/adr-001.md) — Direct implementation of this ADR's core decision.
- [ADR-002: In-process local Whisper and Piper TTS via asyncio.to_thread](adrs/adr-002.md) — Governs the concurrency approach for this module.

## Deliverables
- Rewritten `src/ccbot/transcribe.py` using local `faster-whisper`, no OpenAI/network dependency
- Unit tests with 80%+ coverage **(REQUIRED)**
- Integration test verifying a real short audio fixture transcribes to non-empty text **(REQUIRED)**

## Tests
- Unit tests:
  - [ ] Model singleton is only loaded once across multiple `transcribe_voice` calls (mock the model loader, assert call count)
  - [ ] Valid OGG audio input returns non-empty transcribed text
  - [ ] Empty/silent audio input raises `ValueError`
  - [ ] `transcribe_voice` does not block the event loop (assert it's dispatched via a thread, e.g. by mocking `asyncio.to_thread` and checking it's invoked)
- Integration tests:
  - [ ] Real short Portuguese-language OGG voice fixture transcribes to expected (or reasonably close) text using the actual `small` model — marked `integration` per CCBot's pytest convention
- Test coverage target: >=80%
- All tests must pass

## Success Criteria
- All tests passing
- Test coverage >=80%
- No network calls or OpenAI API key required for transcription to function
- `transcribe_voice` signature unchanged from the caller's perspective
