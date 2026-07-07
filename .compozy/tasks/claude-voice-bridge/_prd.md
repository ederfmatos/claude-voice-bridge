# Claude Voice Bridge — PRD

## Overview

Claude Voice Bridge lets the user talk to a Claude Code session running on their home machine from anywhere, using voice messages sent through Telegram. The user records an audio message on their phone as if talking to Claude directly; the message is transcribed, forwarded into the running Claude Code terminal session, and the reply comes back as both text and spoken audio in the same Telegram conversation.

This solves the problem of Claude Code being tied to a terminal on a fixed machine: today, stepping away from the desk means losing the ability to review progress or respond to prompts (permission requests, clarifying questions, plan approvals) until returning to the keyboard. It is built for a single user (the project owner) who wants hands-free, mobile access to their own coding sessions without paying for cloud AI services beyond what they already use for Claude Code itself.

## Goals

- Enable sending a voice message from a phone and receiving a usable (text + spoken) reply from a real, running Claude Code session, without touching the host machine.
- Operate at zero additional recurring cost — no paid transcription or speech APIs.
- Preserve the terminal as the source of truth: the user must always be able to walk back to the machine and resume the exact same session via `tmux attach`.
- Support multiple concurrent projects/sessions, each addressable independently from Telegram.

## User Stories

- As the project owner, I want to record a voice message describing a task so that I can direct Claude Code without typing on my phone.
- As the project owner, I want to hear Claude Code's reply as audio so that I can stay hands-free (e.g., commuting, walking).
- As the project owner, I want to also see the reply as text so that I can review code snippets, file paths, or long output precisely.
- As the project owner, I want each project I'm working on to have its own conversation thread so that I don't mix up context between unrelated sessions.
- As the project owner, I want to respond to Claude Code's permission prompts and plan approvals from my phone so that a session doesn't stall while I'm away.
- As the project owner, I want only my own Telegram account to be able to control these sessions so that no one else can access my machine or code.
- As the project owner, I want to walk back to my desk and pick up the exact same session in the terminal so that switching between phone and desktop is seamless.

## Core Features

### Voice-in, voice-and-text-out messaging
Send a voice message in a Telegram topic bound to a project session; it is transcribed locally and forwarded to the corresponding Claude Code session as if typed. The session's reply is delivered back to the same topic as both a text message and a synthesized voice message.

### Per-project session topics
Each Telegram topic maps to one Claude Code session running in a tmux window on the host machine, mirroring the existing CCBot session model. Creating a new topic and sending a message starts (or resumes) a session in a chosen project directory. Multiple topics can be active in parallel for different projects.

### Session continuity with the terminal
Sessions run in tmux on the host machine, not in an isolated cloud sandbox. The user can attach to the same tmux window locally at any time and continue exactly where the mobile conversation left off, with full scrollback.

### Interactive prompt handling
When Claude Code raises a permission prompt, an `AskUserQuestion`, or a plan approval, the choice is presented in Telegram (e.g., via inline buttons) so the user can respond without being at the keyboard.

### Single-user access control
Only the project owner's Telegram account can send commands or receive session content. No other user can create, view, or control sessions.

## User Experience

**Primary flow:**
1. User opens the Telegram group/chat for Claude Voice Bridge on their phone.
2. User picks (or creates) the topic for the project they want to work on.
3. User records and sends a voice message describing what they want Claude Code to do.
4. The message is transcribed and forwarded into the bound Claude Code session running on the home machine.
5. As Claude Code works, the user receives real-time updates in the topic (text summaries of actions, and the final reply as both text and audio).
6. If Claude Code needs a decision (permission, question, plan approval), the user is prompted in Telegram and responds via button or short message.
7. User can end the interaction there, or later sit at the machine and `tmux attach` to the same session to continue in the terminal.

**Starting a new project session:**
1. User creates a new topic in the Telegram group.
2. User sends any message (text or voice).
3. A directory picker lets them choose which project to start or resume.
4. The session starts (or resumes) in a tmux window bound to that topic.

**Key considerations:**
- Voice replies should sound natural enough to follow spoken, without requiring the user to read along.
- Long or code-heavy replies remain primarily useful as text; audio covers the conversational/summary parts.
- The experience should feel like continuing one conversation with Claude Code, regardless of whether the user is on the phone or at the terminal.

## High-Level Technical Constraints

- Must run entirely on infrastructure the user already controls (home machine); no new paid cloud services for transcription or speech synthesis.
- Voice transcription and speech synthesis must run locally on the host machine's CPU (no dedicated GPU assumed).
- Must integrate with the user's existing Claude Code CLI installation and tmux workflow without disrupting the ability to use the terminal directly.
- Access must be restricted to the project owner's Telegram account only.

## Non-Goals (Out of Scope)

- Multi-user support or shared access beyond the project owner.
- Cloud-hosted or SDK-based Claude sessions decoupled from the local terminal/tmux.
- Support for messaging platforms other than Telegram.
- Real-time streaming voice conversation (turn-by-turn voice messages are sufficient; this is not a live phone call).
- Video, image, or file-based interactions beyond what Claude Code's terminal session already supports via text.
- Guaranteed transcription accuracy for noisy environments or heavy background noise.

## Phased Rollout Plan

### MVP (Phase 1)
- Fork of CCBot providing: per-topic sessions, tmux bridging, interactive prompt handling, single-user access control.
- Local Whisper-based transcription (speed-prioritized model) replacing CCBot's OpenAI-based transcription.
- Local TTS (e.g., Piper) generating a spoken version of each Claude Code reply, sent alongside the text reply.
- Success criteria to proceed: user can send a voice message from their phone and receive both a text and spoken reply from a real Claude Code session, end-to-end, without touching the host machine.

### Phase 2
- Latency and reliability tuning based on real daily usage (e.g., model size adjustments, handling of very long replies for TTS).
- Improved handling of edge cases: failed transcriptions, session crashes, reconnect behavior.
- Success criteria to proceed: the flow is used regularly (daily/near-daily) without manual intervention on the host machine.

### Phase 3
- Quality-of-life improvements based on observed usage patterns (exact scope to be defined after Phase 2 usage data).

## Success Metrics

- End-to-end voice-in/voice-and-text-out flow works reliably for real coding sessions (subjective: the user trusts it enough to use it instead of waiting to reach a keyboard).
- Zero recurring monetary cost for transcription or speech synthesis.
- The user can resume any mobile-initiated session from the terminal with no loss of context.
- Time from sending a voice message to receiving a usable reply is short enough that the user doesn't abandon the flow and switch to typing.

## Risks and Mitigations

- **Adoption risk**: if voice transcription accuracy or latency is poor, the user reverts to typing or waiting for the desktop. Mitigation: validate real-world accuracy and latency early in the MVP with the user's actual voice and environment; allow falling back to text messages in the same topic.
- **Maintenance risk**: forking a third-party project (CCBot) means upstream changes aren't automatically inherited. Mitigation: keep the fork's modifications isolated to the transcription and TTS modules (per ADR-001) to ease future syncs.
- **Dependency risk**: the flow depends on the host machine being on and reachable, and on Telegram as the delivery channel. Mitigation: none required for MVP — this is an accepted constraint of the single-user, self-hosted design.

## Architecture Decision Records

- [ADR-001: Fork CCBot and replace cloud voice transcription with local Whisper](adrs/adr-001.md) — Adopt CCBot as the base implementation, replacing its OpenAI-based voice transcription with local Whisper and adding local TTS for spoken replies, instead of building a new pipeline from scratch or accepting CCBot's paid dependency as-is.

## Open Questions

- Exact Whisper model variant and Piper voice/language to use are left to the TechSpec phase.
- Whether the host machine needs to stay awake/on a schedule, or is always-on already, is assumed but not confirmed.
- Fork update/sync strategy against upstream CCBot is left to the TechSpec phase.
