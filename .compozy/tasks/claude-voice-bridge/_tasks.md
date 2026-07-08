---
schema_version: "compozy.tasks/v2"
workflow: claude-voice-bridge
graph:
  nodes:
    - id: task_01
      file: task_01.md
    - id: task_02
      file: task_02.md
    - id: task_03
      file: task_03.md
    - id: task_04
      file: task_04.md
    - id: task_05
      file: task_05.md
    - id: task_06
      file: task_06.md
    - id: task_07
      file: task_07.md
    - id: task_08
      file: task_08.md
  edges:
    - from: task_01
      to: task_02
    - from: task_01
      to: task_03
    - from: task_03
      to: task_04
    - from: task_02
      to: task_05
    - from: task_03
      to: task_05
    - from: task_02
      to: task_06
    - from: task_03
      to: task_06
    - from: task_01
      to: task_07
    - from: task_02
      to: task_07
    - from: task_03
      to: task_07
    - from: task_04
      to: task_07
    - from: task_05
      to: task_07
    - from: task_06
      to: task_07
    - from: task_07
      to: task_08
---

# Claude Voice Bridge — Task List

## Tasks

| # | Title | Status | Complexity |
|---|-------|--------|------------|
| 01 | Fork CCBot and set up development environment | completed | low |
| 02 | Rewrite transcribe.py with local faster-whisper | pending | medium |
| 03 | Implement tts.py — text cleanup and Piper synthesis | pending | medium |
| 04 | Wire TTS branch into handle_new_message (bot.py) | pending | low |
| 05 | Add STT/TTS configuration fields | pending | low |
| 06 | Update pyproject.toml dependencies | pending | low |
| 07 | Create systemd user service for always-on execution | pending | low |
| 08 | End-to-end manual validation of voice round-trip | pending | low |
