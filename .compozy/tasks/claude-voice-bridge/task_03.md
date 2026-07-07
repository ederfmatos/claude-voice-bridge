---
status: pending
title: Implement tts.py — text cleanup and Piper synthesis
type: backend
complexity: medium
dependencies:
  - task_01
---

# Task 3: Implement tts.py — text cleanup and Piper synthesis

## Overview
Introduces the new `tts.py` module providing local speech synthesis via Piper, plus a text-cleanup step that strips markdown and code blocks before synthesis so spoken replies sound natural (per ADR-003). This module is new code with no existing CCBot counterpart to modify.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST implement a pure function `prepare_text_for_speech(text: str, max_length: int = 800) -> str` that strips markdown syntax (bold/italic markers, headers, link syntax reduced to label text) and replaces fenced code blocks with a spoken placeholder, then truncates to `max_length`, per ADR-003
- MUST implement `async def synthesize_speech(text: str) -> bytes` that runs `prepare_text_for_speech` and synthesizes the cleaned text into OGG/Opus-encoded audio bytes using a local Piper voice
- MUST load the Piper voice model once at process startup (lazy singleton), not per-request
- MUST run the blocking Piper synthesis call via `asyncio.to_thread`, per ADR-002
- MUST raise `ValueError` if the text is empty after cleanup (nothing meaningful to synthesize)
- MUST default to a Portuguese (pt-BR) Piper voice, configurable via `PIPER_VOICE_PATH` (added in task_05)
</requirements>

## Subtasks
- [ ] 3.1 Implement `prepare_text_for_speech` with markdown stripping, code-block replacement, and truncation
- [ ] 3.2 Implement the Piper voice singleton loader
- [ ] 3.3 Implement `synthesize_speech`, wrapping the blocking Piper call in `asyncio.to_thread` and producing OGG/Opus output
- [ ] 3.4 Confirm the OGG/Opus output format is directly compatible with Telegram's `send_voice` requirements (resolve any needed encoding step, per TechSpec's "Technical Dependencies" note on `ffmpeg`)
- [ ] 3.5 Write unit tests for `prepare_text_for_speech` (table-driven, covering markdown/code/truncation cases) and for `synthesize_speech`

## Implementation Details
See TechSpec "Implementation Design → Core Interfaces" for the exact function signatures, and "Integration Points" for the Piper local-library integration. See ADR-003 for the precise scope and rationale of text cleanup before synthesis.

### Relevant Files
- New: `src/ccbot/tts.py` — new module, no prior version exists
- `src/ccbot/transcribe.py` (post task_02) — reference for the singleton-loader and `asyncio.to_thread` pattern to mirror for consistency

### Dependent Files
- `src/ccbot/bot.py` — will import `tts.synthesize_speech` in task_04; no changes to `bot.py` happen in this task
- `src/ccbot/config.py` — will need `PIPER_VOICE_PATH` and `TTS_MAX_CHARS` fields (added in task_05; this task can reference defaults/constants until task_05 lands)

### Related ADRs
- [ADR-002: In-process local Whisper and Piper TTS via asyncio.to_thread](adrs/adr-002.md) — Governs the concurrency approach and singleton-loading pattern for this module.
- [ADR-003: TTS scope limited to final assistant text replies, with markdown-stripped and truncated input](adrs/adr-003.md) — Direct implementation of this ADR's text-cleanup requirements.

## Deliverables
- New `src/ccbot/tts.py` module with `prepare_text_for_speech` and `synthesize_speech`
- Unit tests with 80%+ coverage **(REQUIRED)**
- Integration test verifying real text produces valid, non-empty audio output **(REQUIRED)**

## Tests
- Unit tests:
  - [ ] `prepare_text_for_speech` strips bold/italic markdown markers (e.g., `**bold**` → `bold`)
  - [ ] `prepare_text_for_speech` strips headers (e.g., `## Title` → `Title`)
  - [ ] `prepare_text_for_speech` reduces markdown links to their label text (e.g., `[text](url)` → `text`)
  - [ ] `prepare_text_for_speech` replaces a fenced code block with the spoken placeholder, preserving surrounding text
  - [ ] `prepare_text_for_speech` truncates text longer than `max_length`, leaving text at or under the limit
  - [ ] `prepare_text_for_speech` leaves text under `max_length` with no code/markdown unchanged (aside from whitespace normalization if applied)
  - [ ] `synthesize_speech` raises `ValueError` when input text is empty after cleanup (e.g., input is only a code block)
  - [ ] Piper voice singleton is only loaded once across multiple `synthesize_speech` calls (mock the loader, assert call count)
- Integration tests:
  - [ ] Real short text input produces valid, non-empty OGG/Opus audio bytes using the actual configured Piper voice — marked `integration` per CCBot's pytest convention
- Test coverage target: >=80%
- All tests must pass

## Success Criteria
- All tests passing
- Test coverage >=80%
- `synthesize_speech` produces audio directly usable by Telegram's `send_voice` without additional conversion steps
- No network calls or paid API required for synthesis to function
