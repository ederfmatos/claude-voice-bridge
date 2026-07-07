# Claude Voice Bridge — TechSpec

## Executive Summary

We fork [six-ddc/ccbot](https://github.com/six-ddc/ccbot), an existing Telegram↔tmux bridge for Claude Code, and modify exactly two areas: voice transcription and text-to-speech. `transcribe.py` is rewritten to use `faster-whisper` (local, CPU-based, `small` model) instead of the OpenAI API. A new `tts.py` module uses Piper to synthesize spoken audio for each final assistant reply and sends it as a Telegram voice message alongside the existing text reply. All other CCBot functionality — topic-based sessions, tmux bridging, interactive prompt handling, single-user access control, persistent state — is adopted unmodified.

The primary trade-off: running Whisper and Piper in-process (via `asyncio.to_thread`) keeps the deployment to a single systemd service with no extra infrastructure, at the cost of sharing CPU and memory with the bot's own event loop — acceptable for a single-user tool, revisited only if real usage shows contention (ADR-002).

## System Architecture

### Component Overview

- **ccbot (forked)** — the existing Telegram bot application (`python-telegram-bot` + `asyncio`). Unmodified except for the two integration points below. Owns Telegram updates, tmux window management, session state, and message routing.
- **transcribe.py (rewritten)** — loads a `faster-whisper` model once at startup; exposes `transcribe_voice(ogg_data: bytes) -> str`, same signature as the original OpenAI-based version, so `bot.py`'s voice-message handler requires no changes beyond the import.
- **tts.py (new)** — loads a Piper voice once at startup; exposes `synthesize_speech(text: str) -> bytes` (OGG/Opus) and the pure helper `prepare_text_for_speech(text: str, max_length: int) -> str` for markdown stripping and truncation (ADR-003).
- **bot.py (modified, minimal)** — in `handle_new_message`, when a `NewMessage` has `content_type == "text"`, `role == "assistant"`, and `is_complete == True`, call `tts.synthesize_speech` after the existing text reply is enqueued, then send the resulting audio via `bot.send_voice` to the same topic.
- **Host machine (existing)** — runs the Claude Code CLI in tmux windows, as today. No changes.

Data flow: Telegram voice message → `transcribe_voice` (Whisper, in a worker thread) → text forwarded to the bound tmux window via existing `tmux_manager` → Claude Code processes it in its running session → `session_monitor` detects the new assistant message in the session JSONL (existing mechanism, unmodified) → `handle_new_message` sends the text reply (existing) and, for final assistant text, also generates and sends a voice reply (new) → both land in the same Telegram topic.

## Implementation Design

### Core Interfaces

```python
# transcribe.py — same external signature as today, new internal implementation
async def transcribe_voice(ogg_data: bytes) -> str:
    """Transcribe OGG voice data to text using a local faster-whisper model.

    Raises:
        ValueError: If the model returns an empty transcription.
    """
    ...

# tts.py — new module
def prepare_text_for_speech(text: str, max_length: int = 800) -> str:
    """Strip markdown/code blocks and truncate text for natural speech synthesis."""
    ...

async def synthesize_speech(text: str) -> bytes:
    """Synthesize OGG/Opus audio from text using a local Piper voice.

    Raises:
        ValueError: If text is empty after cleanup.
    """
    ...
```

### Data Models

No new persistent data models. Reuses CCBot's existing `NewMessage` dataclass (`session_monitor.py`) as the trigger for TTS — no fields are added to it. No new database, file format, or schema is introduced; Whisper and Piper model files are read-only assets on disk, not application data.

### API Endpoints

Not applicable — CCBot has no HTTP API; all interaction is via the Telegram Bot API (unchanged) and tmux (unchanged).

## Integration Points

- **faster-whisper (local library)** — runs the Whisper `small` model on-device via CTranslate2. No network calls, no API key. Model weights downloaded once on first run (or pre-fetched during setup) and cached locally.
- **Piper (local library/binary)** — runs a local ONNX voice model (`pt_BR-faber-medium` or user's preferred pt-BR voice) on-device. No network calls, no API key. Voice model file downloaded once and stored locally.
- **Telegram Bot API** — unchanged from CCBot; `send_voice` (already used elsewhere in `python-telegram-bot`) is the only new API call, sending the synthesized OGG/Opus bytes as a voice message.

## Impact Analysis

| Component | Impact Type | Description and Risk | Required Action |
|-----------|-------------|---------------------|-----------------|
| `transcribe.py` | Modified | Full rewrite: OpenAI HTTP call → local faster-whisper. Risk: transcription latency/accuracy differs from OpenAI baseline. | Rewrite module; validate with real Portuguese voice samples during MVP. |
| `tts.py` | New | New module for speech synthesis and text cleanup. Risk: none to existing behavior (net-new code path). | Implement and unit-test. |
| `bot.py` (`handle_new_message`) | Modified | Small addition: trigger TTS generation and `send_voice` call for final assistant text replies. Risk: low, isolated `if` branch; must not block or break the existing text-reply path if TTS fails. | Add branch with try/except so a TTS failure never prevents the text reply from being sent. |
| `config.py` | Modified | Add config fields: `WHISPER_MODEL` (default `small`), `PIPER_VOICE_PATH`, `TTS_MAX_CHARS` (default 800). Remove `OPENAI_API_KEY`/`OPENAI_BASE_URL` requirement for transcription (kept optional/unused or removed). | Extend config loading; update `.env` template and README. |
| `pyproject.toml` | Modified | Add `faster-whisper` and `piper-tts` (or equivalent Piper Python binding) as dependencies; remove reliance on `httpx` for transcription (still used elsewhere, keep as-is). | Update dependency list. |
| Host machine | Operational | New systemd user service definition for always-on execution. Risk: service must restart cleanly after crashes/reboots. | Write and install systemd unit file per ADR decision on deployment. |

## Testing Approach

### Unit Tests

- `prepare_text_for_speech`: table-driven tests covering markdown stripping (bold, italics, headers, links), code block replacement, and truncation boundary behavior (exact `max_length`, just under, just over).
- `transcribe_voice`: test with a fixture OGG file against a real (small) faster-whisper model run, asserting non-empty text is returned; test the empty-transcription-raises-`ValueError` path with a silent/empty audio fixture.
- `synthesize_speech`: test that valid text produces non-empty OGG/Opus bytes; test that empty text (post-cleanup) raises `ValueError`.
- `handle_new_message` TTS branch: test that TTS is triggered only for `content_type="text"`, `role="assistant"`, `is_complete=True`, and not for `thinking`/`tool_use`/`tool_result`/incomplete messages — using mocked `synthesize_speech`.

### Integration Tests

- End-to-end: send a real (recorded) OGG voice fixture through `transcribe_voice`, forward the resulting text through a mocked tmux window, and verify a follow-up assistant `NewMessage` triggers both a text `send_message` and an audio `send_voice` call (mocked Telegram `Bot`).
- Marked `integration` per existing CCBot pytest convention (`pytest.ini_options` marker), since these tests load real model weights and are slower than unit tests.

## Development Sequencing

### Build Order

1. Fork the CCBot repository on GitHub and set up the local development environment (`uv sync`), with `upstream` remote configured — no dependencies.
2. Implement `transcribe.py` rewrite (faster-whisper, `asyncio.to_thread`) with unit tests — depends on step 1 (forked repo, dev environment).
3. Implement `tts.py` (`prepare_text_for_speech` + `synthesize_speech`) with unit tests — depends on step 1; independent of step 2, can be built in parallel.
4. Wire the `handle_new_message` TTS branch in `bot.py`, calling `tts.synthesize_speech` and `bot.send_voice` — depends on step 3 (needs `tts.py`'s public interface).
5. Extend `config.py` and `.env` template with `WHISPER_MODEL`, `PIPER_VOICE_PATH`, `TTS_MAX_CHARS` — depends on steps 2 and 3 (needs to know what config both modules require).
6. Update `pyproject.toml` dependencies and remove/deprecate unused OpenAI transcription config — depends on steps 2 and 3.
7. Write and install the systemd user service unit for always-on execution — depends on steps 1–6 (needs a working, installable application).
8. End-to-end manual validation: send a real voice message from the phone and confirm text + audio reply round-trip — depends on step 7 (needs the service actually running continuously).

### Technical Dependencies

- Local machine must have enough free disk space and RAM to hold the Whisper `small` model and the Piper `pt_BR` voice model simultaneously in memory alongside the bot process (a few hundred MB to ~1GB combined, no GPU required).
- `ffmpeg` (or equivalent) may be required for OGG/Opus encoding/decoding depending on the chosen Piper output pipeline — confirm during implementation of step 3.
- A GitHub account/repo to host the fork (per ADR-002's chosen fork strategy).

## Monitoring and Observability

- Reuse CCBot's existing `logging` setup; add log lines at `INFO` level for: transcription start/duration/result length, TTS synthesis start/duration/output size, and any TTS failure (caught and logged, not raised, per Impact Analysis row for `bot.py`).
- No metrics dashboard or alerting is in scope for a single-user personal tool; `journalctl --user -u ccbot` (via the systemd service) is the operational visibility mechanism.

## Technical Considerations

### Key Decisions

- **Decision**: Fork CCBot rather than build from scratch or use it unmodified. **Rationale**: reuses a working tmux bridge; only the transcription/TTS layer needs to change to meet the free/self-hosted requirement. **Trade-offs**: ongoing fork maintenance burden. **Alternatives rejected**: from-scratch build (too much duplicated effort), unmodified CCBot (fails the free/self-hosted requirement). See ADR-001.
- **Decision**: Run Whisper and Piper in-process via `asyncio.to_thread`, no separate services. **Rationale**: single-user load doesn't justify the operational overhead of extra processes/ports. **Trade-offs**: shared CPU/memory with the bot process. **Alternatives rejected**: HTTP microservices, dedicated worker queue. See ADR-002.
- **Decision**: TTS triggers only on final assistant text replies, with markdown-stripped and truncated input. **Rationale**: keeps audio short, relevant, and pleasant; avoids reading code/tool noise aloud. **Trade-offs**: very long replies are only partially represented in audio (full detail remains in text). **Alternatives rejected**: TTS on every message type, raw unprocessed text to TTS. See ADR-003.

### Known Risks

- **Transcription/synthesis latency on CPU-only hardware** could make the flow feel slow enough that the user reverts to typing (PRD adoption risk). Mitigation: `small` Whisper model and a lightweight Piper voice were chosen specifically to bound latency; validate against real usage in step 8 and revisit model size if too slow.
- **Fork drift from upstream CCBot** — future upstream features/fixes require manual merge. Mitigation: changes are isolated to `transcribe.py`, `tts.py`, and one small branch in `bot.py`/`config.py`/`pyproject.toml`, minimizing merge-conflict surface (ADR-002).
- **Piper Python packaging maturity** — the exact Piper Python binding/package to depend on needs confirming at implementation time (native binary vs. Python wheel); flagged as an area to resolve during step 3, not a blocking unknown for the overall design.

## Architecture Decision Records

- [ADR-001: Fork CCBot and replace cloud voice transcription with local Whisper](adrs/adr-001.md) — Adopt CCBot as the base, replacing its paid OpenAI transcription with local Whisper and adding local TTS, instead of building from scratch or accepting the paid dependency.
- [ADR-002: In-process local Whisper and Piper TTS via asyncio.to_thread](adrs/adr-002.md) — Run both engines in the same process using thread-pool offloading, instead of separate microservices or a dedicated worker queue, to minimize deployment complexity for single-user scale.
- [ADR-003: TTS scope limited to final assistant text replies, with markdown-stripped and truncated input](adrs/adr-003.md) — Only synthesize audio for complete assistant text messages, with markdown/code stripped and length capped, instead of voicing every notification type or raw unprocessed text.
