---
status: pending
title: Wire TTS branch into handle_new_message (bot.py)
type: backend
complexity: low
dependencies:
  - task_03
---

# Task 4: Wire TTS branch into handle_new_message (bot.py)

## Overview
Connects the new `tts.py` module (task_03) to CCBot's existing message-handling flow, so that final assistant text replies also get a spoken voice reply sent to the same Telegram topic, alongside the existing text reply. This is the integration point that makes ADR-003's "only final assistant text" rule concrete.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST trigger `tts.synthesize_speech` only when a `NewMessage` has `content_type == "text"`, `role == "assistant"`, and `is_complete == True`, per ADR-003
- MUST NOT trigger TTS for `thinking`, `tool_use`, `tool_result`, or non-complete (streaming) messages
- MUST send the resulting audio via the Telegram bot's `send_voice` call to the same topic (`thread_id`) as the existing text reply for that message
- MUST NOT block or prevent the existing text reply from being sent if TTS synthesis fails — wrap the TTS call in error handling that logs the failure and continues, per TechSpec's Impact Analysis row for `bot.py`
- MUST log TTS synthesis start, duration, and outcome (success/failure) at `INFO` level, per TechSpec "Monitoring and Observability"
</requirements>

## Subtasks
- [ ] 4.1 Add a conditional branch in `handle_new_message` that checks the `content_type`/`role`/`is_complete` condition for TTS eligibility
- [ ] 4.2 Call `tts.synthesize_speech` for eligible messages and send the resulting audio via `send_voice`, targeting the same `thread_id`/topic as the text reply
- [ ] 4.3 Wrap the TTS call in try/except so a failure is logged but never raises past this branch or blocks the text reply
- [ ] 4.4 Add `INFO`-level logging for TTS synthesis start/duration/outcome
- [ ] 4.5 Write tests verifying the branch fires only for the correct message shape and never breaks the existing text-reply path

## Implementation Details
See TechSpec "System Architecture → Component Overview" for the data-flow description of where this branch fits in `handle_new_message`, and the "Impact Analysis" table row for `bot.py` for the required failure-isolation behavior.

### Relevant Files
- `src/ccbot/bot.py` — `handle_new_message` function (see current implementation around the `msg.is_complete` branch and `enqueue_content_message` call) is the integration point for this task
- `src/ccbot/tts.py` (from task_03) — provides `synthesize_speech`, called from this task

### Dependent Files
- `src/ccbot/handlers/message_sender.py` — may be relevant if `send_voice` needs a safe-send wrapper consistent with existing `safe_reply`/`safe_send` patterns; confirm during implementation whether to add a `safe_send_voice` helper or call `bot.send_voice` directly with local try/except

### Related ADRs
- [ADR-003: TTS scope limited to final assistant text replies, with markdown-stripped and truncated input](adrs/adr-003.md) — Direct implementation of this ADR's triggering condition.
- [ADR-002: In-process local Whisper and Piper TTS via asyncio.to_thread](adrs/adr-002.md) — Relevant to how the async `synthesize_speech` call is awaited within the existing async handler.

## Deliverables
- Modified `src/ccbot/bot.py` with the TTS branch wired into `handle_new_message`
- Unit tests with 80%+ coverage **(REQUIRED)**
- Integration test verifying a full `NewMessage` triggers both the existing text send and the new voice send **(REQUIRED)**

## Tests
- Unit tests:
  - [ ] A `NewMessage` with `content_type="text"`, `role="assistant"`, `is_complete=True` triggers a call to `synthesize_speech` (mocked)
  - [ ] A `NewMessage` with `content_type="thinking"` does not trigger `synthesize_speech`
  - [ ] A `NewMessage` with `content_type="tool_use"` does not trigger `synthesize_speech`
  - [ ] A `NewMessage` with `is_complete=False` (streaming) does not trigger `synthesize_speech`
  - [ ] When `synthesize_speech` raises an exception, the existing text reply is still sent and no exception propagates out of `handle_new_message`
- Integration tests:
  - [ ] A mocked complete assistant `NewMessage` results in both a `send_message`-equivalent text delivery and a `send_voice` call to the same `thread_id` (mocked Telegram `Bot`)
- Test coverage target: >=80%
- All tests must pass

## Success Criteria
- All tests passing
- Test coverage >=80%
- TTS failures never prevent or delay the existing text reply
- Voice replies land in the same Telegram topic as the corresponding text reply
