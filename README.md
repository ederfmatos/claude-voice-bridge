# Claude Voice Bridge

Telegram ↔ Claude Code voice bridge: send voice messages from your phone, receive text and spoken replies from a running Claude Code session.

Built on a fork of [six-ddc/ccbot](https://github.com/six-ddc/ccbot).

## Fork

| Remote | URL |
|--------|-----|
| `origin` | `git@github.com:ederfmatos/ccbot.git` |
| `upstream` | `https://github.com/six-ddc/ccbot.git` |

The fork lives at `ccbot/` within this repository. To sync with upstream:

```bash
git -C ccbot fetch upstream
git -C ccbot merge upstream/main
```

## Setup

### Prerequisites

- Python >= 3.12
- [uv](https://docs.astral.sh/uv/) package manager
- tmux

### Installation

```bash
cd ccbot
uv sync --extra dev
```

### Configuration

Create `~/.ccbot/.env`:

```
TELEGRAM_BOT_TOKEN=your_bot_token_here
ALLOWED_USERS=123456789,987654321
```

### Verify

```bash
cd ccbot
uv run pytest          # Run the existing test suite
uv run ccbot           # Start the bot (requires a valid Telegram token)
```
