# sns-discord-bot

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9?logo=astral&logoColor=white)
![Ruff](https://img.shields.io/badge/Linter-Ruff-D7FF64?logo=ruff&logoColor=black)
![SQLite](https://img.shields.io/badge/Storage-SQLite%20WAL-003B57?logo=sqlite&logoColor=white)

Automated Python bot that monitors new posts from **FANS**, **YouTube**, **X (Twitter)**, and **Instagram** and delivers them to Discord channels or threads via **Discord Webhooks**.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [VPS Deployment](#vps-deployment)
- [Project Structure](#project-structure)
- [Testing & Development](#testing--development)
- [Contributing](#contributing)

---

## Features

- **Multi-Source Monitoring:**
  - **FANS:** Polls artist posts via GraphQL API, manages and automatically rotates `accessToken` / `refreshToken` safely in SQLite, and labels paid posts with `[Premium]`.
  - **YouTube:** Receives real-time video and livestream notifications via WebSub (`ytnoti`), tracks `upcoming` streams periodically, and delivers alerts once they go live or premiere.
  - **X (Twitter):** Polls X Lists via `tweety-ns` with randomized polling jitter and configurable filtering for retweets and replies.
  - **Instagram:** Polls feed posts (excluding Reels and Stories) via `instagrapi` with a configurable post-age cutoff to ignore old pinned posts.
- **Discord Webhook Delivery:**
  - Formats messages cleanly with a direct link button pointing to the original post.
  - Temporarily downloads and attaches images, videos, and audio within Discord limits (up to 10 files and ~8.5 MB per batch), falling back to thumbnails or source links when files exceed configured thresholds.
  - Supports per-source role pings and FANS member role tags.
- **Optional AI Translation (Google Gemini):**
  - Translates post text into the configured target language (default: `vi`) via the Gemini REST API while preserving emojis and line breaks, falling back to the original text if skipped or on error.
- **24/7 Reliability:**
  - Initializes a baseline on the first run to prevent spamming historical posts.
  - Uses **SQLite (WAL mode)** for deduplication and an exponential-backoff `retry_queue` for failed deliveries.
  - Supports **Quiet Hours** (default `01:00–08:00` `Asia/Seoul`) to pause polling overnight.
  - Redacts sensitive secrets (webhook URLs, API keys, tokens, and secrets) from logs.

---

## Requirements

- **Python** `>= 3.11`
- [**uv**](https://docs.astral.sh/uv/) for environment and dependency management
- **Discord Webhook URLs** for target channels or threads
- *(Optional)* HTTPS domain (e.g., DuckDNS + Caddy) if enabling real-time YouTube WebSub on a VPS
- *(Optional)* `GEMINI_API_KEY` for AI translation

---

## Installation

```bash
git clone https://github.com/vnmixx/sns-discord-bot.git
cd sns-discord-bot
uv sync
cp .env.example .env
```

Fill in the required values in `.env` before running the bot.

---

## Configuration

All settings are loaded from `.env` (see [`.env.example`](.env.example) for the complete reference).

### 1. Discord Webhooks & Targets

| Variable | Description |
| :--- | :--- |
| `FANS_TARGET_CHANNELS` | *(Required)* Comma-separated Discord channel/thread URLs or IDs for FANS |
| `FANS_WEBHOOK_URL` | Discord Webhook URL for FANS posts |
| `YOUTUBE_TARGET_CHANNELS` | Target Discord channel/thread URLs or IDs for YouTube |
| `YOUTUBE_WEBHOOK_URL` | Discord Webhook URL for YouTube |
| `X_TARGET_CHANNELS` | Target Discord channel/thread URLs or IDs for X |
| `X_WEBHOOK_URL` | Discord Webhook URL for X |
| `IG_TARGET_CHANNELS` | Target Discord channel/thread URLs or IDs for Instagram |
| `IG_WEBHOOK_URL` | Discord Webhook URL for Instagram |

### 2. Source Settings

- **FANS:** `FANS_GROUP_ID`, `FANS_GROUP_CODE`, `FANS_CATEGORY`, `FANS_PING_ROLE_ID`, `FANS_MEMBER_ROLE_IDS` (`artist:role_id`), `FANS_CLIENT_VERSION`, `FANS_LANGUAGE`, `FANS_REFRESH_THRESHOLD_SECONDS`.
- **YouTube (`ytnoti` WebSub):** `YOUTUBE_CHANNEL_IDS`, `YOUTUBE_CHANNEL_WEBHOOKS` (`CHANNEL_ID=WEBHOOK_URL`), `YOUTUBE_NO_TRANSLATE_CHANNELS`, `YOUTUBE_NO_SHORTS_CHANNELS`, `YOUTUBE_CALLBACK_URL`, `YOUTUBE_WEBHOOK_HOST`, `YOUTUBE_WEBHOOK_PORT`, `YOUTUBE_WEBHOOK_SECRET`, `YOUTUBE_PING_ROLE_ID`, `YOUTUBE_UPCOMING_CHECK_SECONDS`.
- **X (Twitter):** `X_LIST_ID` (URL or numeric List ID), `X_AUTH_TOKEN`, `X_SESSION_PATH`, `X_PING_ROLE_ID`, `X_INCLUDE_RETWEETS`, `X_INCLUDE_REPLIES`, `X_POLL_INTERVAL_SECONDS`, `X_POLL_JITTER_SECONDS`.
- **Instagram:** `IG_USERNAMES`, `IG_SESSION_PATH`, `IG_SESSION_ID`, `IG_PING_ROLE_ID`, `IG_POLL_INTERVAL_SECONDS`, `IG_POLL_JITTER_SECONDS`, `IG_MAX_POST_AGE_HOURS`.

### 3. AI Translation, Quiet Hours & Storage

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | *(empty)* | Google Gemini API key (leave empty to disable translation) |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Gemini model used for translation |
| `TRANSLATE_TARGET_LANG` | `vi` | Target translation language |
| `QUIET_HOURS_TIMEZONE` | `Asia/Seoul` | Timezone for Quiet Hours |
| `QUIET_HOURS_START` / `END` | `1` / `8` | Start and end hour to pause polling |
| `DB_PATH` | `data/bot.db` | SQLite database file path |
| `LOG_DIR` / `LOG_LEVEL` | `data/logs` / `INFO` | Rotating log directory and log level |

---

## Usage

### 1. Bootstrap FANS Session (Initial Setup or When `EXPIRED`)

```bash
uv run sns-bot bootstrap-fans --file data/fans-bootstrap.json
```

*(Alternatively, pass `--access-token`, `--refresh-token`, and `--client-uuid` directly.)*

> **Note:** Keep FANS session refreshing on a single machine (such as your VPS) and avoid running parallel browser sessions with the same credentials to prevent token rotation conflicts.

### 2. Check Status & Connectivity

```bash
# Inspect FANS session status, baselines, and retry queues
uv run sns-bot status

# Send a test message to Discord Webhook (defaults to FANS target)
uv run sns-bot test-discord

# Test YouTube metadata inspection and delivery (add --dry-run to skip sending)
uv run sns-bot test-youtube <VIDEO_ID> --dry-run
```

### 3. Run the Bot

```bash
# Start the full scheduler (FANS, X, IG polling + YouTube WebSub listener)
uv run sns-bot start

# Override FANS polling interval (seconds) or run in dry-run mode
uv run sns-bot start --interval 300 --dry-run

# Run a single polling cycle manually (all | fans | x | ig)
uv run sns-bot run --source all --dry-run

# Start the standalone YouTube ytnoti WebSub server
uv run sns-bot youtube-serve
```

---

## VPS Deployment

To run continuously on a Linux VPS (Ubuntu/Debian) via `systemd`:

```bash
bash deploy/setup.sh
```

The script secures `.env` (`600`) and `data/` (`700`), then installs and starts `sns-bot.service`.

See [`docs/vps-deploy.md`](docs/vps-deploy.md) for full instructions on configuring **DuckDNS + Caddy HTTPS + `systemd`**.

---

## Project Structure

```text
sns-discord-bot/
├── deploy/                 # Caddyfile, systemd unit files, and VPS setup script
├── docs/                   # VPS deployment guide
├── src/sns_bot/
│   ├── discord/            # Discord Webhook client, message formatter, and link buttons
│   ├── sources/            # Platform adapters (fans, youtube, x, ig)
│   ├── storage/            # SQLite persistence layer (WAL, sessions, posted items, retries)
│   ├── config.py           # Environment / .env configuration via pydantic-settings
│   ├── main.py             # CLI entrypoint (`sns-bot`) and scheduler
│   ├── media.py            # Media size checks and temporary download pipeline
│   ├── models.py           # Normalized data models (Post, MediaItem)
│   ├── runner.py           # Cycle orchestrator (baseline, dedupe, translation, delivery, retries)
│   └── translator.py       # Optional Gemini REST API translation
├── tests/                  # Unit and integration tests (pytest, respx)
├── .env.example            # Environment variable template
└── pyproject.toml          # Project metadata, dependencies, and Ruff/Pytest config
```

---

## Testing & Development

```bash
# Run the test suite
uv run pytest

# Run linter checks with Ruff
uv run ruff check .
```

---

## Contributing

Contributions (bug reports, feature suggestions, and Pull Requests) are welcome. Before opening a PR, please ensure `uv run pytest` and `uv run ruff check .` pass without errors.
