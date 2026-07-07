---
status: pending
title: End-to-end manual validation of voice round-trip
type: test
complexity: low
dependencies:
  - task_07
---

# Task 8: End-to-end manual validation of voice round-trip

## Overview
Validates the complete PRD success criterion — sending a real voice message from a phone and receiving both a text and spoken reply from a live Claude Code session — against the fully deployed, always-on service from task_07. This is the final acceptance check before considering the MVP (PRD Phase 1) complete.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST validate the full flow described in PRD "User Experience → Primary flow": record a voice message on a real phone, send it in a bound Telegram topic, and confirm the message reaches the corresponding tmux-hosted Claude Code session
- MUST confirm the assistant's reply arrives in the same Telegram topic as both a text message and a voice message
- MUST confirm the user can `tmux attach` on the host machine at any point and see the exact same session/conversation, per PRD "Session continuity with the terminal"
- MUST record observed end-to-end latency (voice sent → reply received) as a reference data point for the PRD's Phase 2 tuning goals
- MUST verify the single-user access restriction: an unauthorized Telegram account cannot interact with the bot
</requirements>

## Subtasks
- [ ] 8.1 Perform the full primary flow from a real phone: create/select a topic, send a voice message, observe the forwarded text in the tmux session
- [ ] 8.2 Confirm the Claude Code reply arrives as both text and voice in the same topic
- [ ] 8.3 Attach to the tmux session on the host machine and confirm full context/scrollback continuity with what was seen on the phone
- [ ] 8.4 Test at least one interactive prompt scenario (e.g., a permission prompt or `AskUserQuestion`) end-to-end from the phone
- [ ] 8.5 Attempt access from an unauthorized Telegram account and confirm it is rejected
- [ ] 8.6 Record observed latency and any friction points for future Phase 2 tuning, per PRD "Success Metrics"

## Implementation Details
This task validates behavior end-to-end; it does not introduce new application code. See PRD "User Experience" and "Success Metrics" sections, and TechSpec "Development Sequencing → Build Order" step 8, for the exact acceptance bar.

### Relevant Files
- No source files are modified by this task. Validation is performed against the deployed service from task_07.

### Dependent Files
- None.

### Related ADRs
- No ADR governs this validation task directly; it verifies the outcomes of ADR-001, ADR-002, and ADR-003 collectively.

## Deliverables
- A written validation report (can be a short markdown note in this task directory or the project README) covering: flow completion status, observed latency, interactive-prompt test result, and unauthorized-access test result
- Confirmation that the PRD's MVP success criterion is met
- Unit tests: N/A (manual end-to-end validation task)

## Tests
- Unit tests:
  - [ ] N/A — this task is itself an integration/acceptance test of the whole system
- Integration tests:
  - [ ] Full primary flow (voice in → text+voice reply out) completes successfully from a real phone against the live deployed service
  - [ ] `tmux attach` on the host machine shows full continuity with the mobile-initiated conversation
  - [ ] An interactive prompt (permission or `AskUserQuestion`) is handled correctly from the phone
  - [ ] An unauthorized Telegram account is rejected by the bot
- Test coverage target: N/A (validation task, not new code)
- All validation steps must pass

## Success Criteria
- All validation steps passing
- PRD's MVP success criterion ("user can send a voice message from their phone and receive both a text and spoken reply from a real Claude Code session, end-to-end, without touching the host machine") is confirmed met
- Observed latency and any friction points are documented for Phase 2 planning
