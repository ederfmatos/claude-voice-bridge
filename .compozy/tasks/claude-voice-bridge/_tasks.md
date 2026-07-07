# Claude Voice Bridge — Task List

## Tasks

| # | Title | Status | Complexity | Dependencies |
|---|-------|--------|------------|--------------|
| 01 | Fork CCBot and set up development environment | pending | low | — |
| 02 | Rewrite transcribe.py with local faster-whisper | pending | medium | task_01 |
| 03 | Implement tts.py — text cleanup and Piper synthesis | pending | medium | task_01 |
| 04 | Wire TTS branch into handle_new_message (bot.py) | pending | low | task_03 |
| 05 | Add STT/TTS configuration fields | pending | low | task_02, task_03 |
| 06 | Update pyproject.toml dependencies | pending | low | task_02, task_03 |
| 07 | Create systemd user service for always-on execution | pending | low | task_01, task_02, task_03, task_04, task_05, task_06 |
| 08 | End-to-end manual validation of voice round-trip | pending | low | task_07 |
