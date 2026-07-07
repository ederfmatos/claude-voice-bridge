---
status: pending
title: Create systemd user service for always-on execution
type: infra
complexity: low
dependencies:
  - task_01
  - task_02
  - task_03
  - task_04
  - task_05
  - task_06
---

# Task 7: Create systemd user service for always-on execution

## Overview
Packages the fully implemented bot as a `systemd --user` service with automatic restart, so it runs continuously on the host machine and survives crashes or reboots without manual intervention — a core requirement from the PRD ("respond without touching the host machine").

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST create a `systemd --user` unit file that starts the bot process (`ccbot` entry point, per the fork's `pyproject.toml` `[project.scripts]`)
- MUST configure automatic restart on failure (`Restart=on-failure` or equivalent)
- MUST ensure the service can be enabled to start automatically on machine boot/login (`systemctl --user enable`)
- MUST document installation steps (copying the unit file, `systemctl --user daemon-reload`, `enable`, `start`) in the project README
- MUST verify logs are accessible via `journalctl --user -u <service-name>`, per TechSpec "Monitoring and Observability"
- SHOULD verify the service correctly picks up the `~/.ccbot/.env` configuration and the tmux session it depends on
</requirements>

## Subtasks
- [ ] 7.1 Write the systemd user unit file (service name, exec command, restart policy, environment)
- [ ] 7.2 Document installation and enablement steps in the README
- [ ] 7.3 Test that the service starts cleanly on a manual `systemctl --user start`
- [ ] 7.4 Test that the service recovers automatically after a simulated crash (e.g., manually killing the process)
- [ ] 7.5 Confirm `journalctl --user -u <service-name>` shows the expected startup and operational log lines

## Implementation Details
See TechSpec "Development Sequencing → Build Order" step 7, and "Monitoring and Observability" for the logging/observability expectations this service must satisfy.

### Relevant Files
- New: a systemd unit file (e.g., `deploy/ccbot.service` or similar path within the forked repo) — created by this task
- `README.md` (in the fork) — installation/enablement documentation

### Dependent Files
- None — this task packages the already-implemented application; it does not modify application source code.

### Related ADRs
- No ADR directly governs deployment mechanics; this task operationalizes the "always-on, single-user, self-hosted" framing established across ADR-001 and ADR-002.

## Deliverables
- New systemd user unit file with restart-on-failure configured
- README section documenting installation and enablement
- Confirmation that the service starts, survives a crash, and restarts automatically
- Unit tests: N/A (infrastructure/deployment artifact, not application code)

## Tests
- Unit tests:
  - [ ] N/A — this task produces a deployment artifact, not testable application logic
- Integration tests:
  - [ ] Manual `systemctl --user start <service-name>` successfully starts the bot and it responds to a test Telegram message
  - [ ] Killing the bot process directly (`kill -9`) results in `systemd` automatically restarting it within the configured restart policy
  - [ ] `journalctl --user -u <service-name>` shows startup and message-handling log lines
- Test coverage target: N/A (no new application code)
- All verification steps must pass

## Success Criteria
- Service starts automatically on manual invocation and (if configured) on machine boot/login
- Service automatically restarts after a crash
- Logs are visible and useful via `journalctl`
- README accurately documents the full installation process
