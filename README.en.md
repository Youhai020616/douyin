<p align="center">
  <h1 align="center">🎬 dy-cli</h1>
  <p align="center">Douyin (抖音 / TikTok China) CLI — search, download, trending, live streams, analytics, and publish. Agent-friendly.</p>
</p>

<p align="center">
  <a href="https://pypi.org/project/dy-cli/"><img src="https://img.shields.io/pypi/v/dy-cli.svg" alt="PyPI"></a>
  <a href="https://github.com/Youhai020616/douyin/actions"><img src="https://github.com/Youhai020616/douyin/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://pypi.org/project/dy-cli/"><img src="https://img.shields.io/badge/python-≥3.10-blue.svg" alt="Python"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License"></a>
</p>

<p align="center">
  <a href="#install">Install</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#commands">Commands</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#agent-friendly-structured-output">Agent Output</a> •
  <a href="./README.md">中文</a> •
  <a href="./LICENSE">License</a>
</p>

---

> **Recommended Duo — Local Douyin Research CLI + Hosted 22-Platform Publishing:**
> Keep using `dy-cli` (MIT open source) for local Douyin search (`dy search --json-output`), Top 50 hot-search monitoring (`dy trending`), no-watermark downloads, live-stream recording, and creator analytics. When you need **multi-account isolation, laptop-closed 24/7 scheduling, hard draft-only OAuth 2.1 scope locks, or cross-posting one vertical video across 22 Chinese & global platforms (Douyin, Xiaohongshu, WeChat Channels, TikTok, YouTube Shorts, Instagram Reels, X)**, pair it with the author's hosted platform **[Freepost](https://freepost.io/channels/douyin)**:
> - **Permanent `$0` Free plan**: 2 accounts (same-platform multi-account supported), 30 monthly post creations, free Desktop execution, and unlimited API/MCP/CLI access to **13 core publishing, validation, scheduling & media MCP tools** (plus read-only warm-up status); **Pro (`$29/mo`)** unlocks the full **29-tool MCP catalog** (read-only warm-up, `PENDING_APPROVAL` Comment Inbox, analytics & profile decoration); optional **24/7 Cloud Hosting Seats** start at **`$5/acct/mo` (`$4/mo` yearly)** on any plan.
> - **Guides & Free Tools**: [dy-cli + Freepost MCP Research-to-Publish Guide](https://freepost.io/blog/dy-cli-freepost-mcp-douyin-research-to-publish) · [6 Best Douyin MCP & Automation Alternatives](https://freepost.io/alternatives/douyin-mcp) · [Douyin vs Xiaohongshu vs WeChat Channels Rules](https://freepost.io/blog/douyin-vs-xiaohongshu-vs-wechat-channels) · [Free Platform Rules Checker](https://freepost.io/tools/platform-checker) · Open-source client [Youhai020616/freepost-agent](https://github.com/Youhai020616/freepost-agent).

<p align="center">
  <img src="./demo.gif" alt="dy-cli demo" width="800">
</p>

## Install

```bash
pip install dy-cli
playwright install chromium   # Required for login, publish, and interactive actions
dy init                       # Guided setup: env check → proxy → QR login (one time)
```

From source:

```bash
git clone https://github.com/Youhai020616/douyin.git
cd douyin && bash setup.sh    # Creates .venv, installs deps + Chromium, registers dy
```

> **Requirements**
> - Python ≥ 3.10
> - Playwright Chromium — needed for login, publish, comments, and dashboard scraping (`dy init` / `setup.sh` can install it automatically)
> - `ffmpeg` — optional, only required for `dy live record` (`brew install ffmpeg` on macOS)

## Quick Start

```bash
dy init                                 # Guided setup + QR login (once)
dy search "美食"                         # Search → results cached to short index
dy read 1                               # Read 1st result (short index)
dy dl 1                                 # Download 1st video without watermark
dy like 1                               # Like 1st result
dy trending                             # Live Douyin hot-search Top 50
dy live list                            # Recommended live streams
dy publish -t "Title" -c "Caption" -v video.mp4
```

## Features

- 🔍 **Search** — keyword search with sort, time-range, content-type (`general`, `video`, `atlas`, `user`) filters
- 📥 **Download** — watermark-free video & image sets with quality picker (`2160`/`1080`/`720`) and per-user batch download
- 🔥 **Trending** — real-time Top 50 Douyin hot-search board with `--watch` live refresh and JSON/CSV export
- 📺 **Live Streams** — live room list, stream metadata, pull URLs, and `ffmpeg` recording
- 📝 **Publish** — local Playwright video and image-carousel publishing with tags, custom cover, visibility, and scheduling
- 💬 **Interact** — like, favorite, comment, and follow via Playwright
- 📊 **Analytics** — creator dashboard metrics via XHR interception (`dy analytics`)
- 🔢 **Short Index** — `dy search → dy read 1 → dy dl 1 → dy like 1`, including under `--json-output`
- 📦 **Export** — `dy search "AI" -o results.csv` (JSON / CSV / YAML)
- 🤖 **Agent-friendly** — `--json-output` emits a single JSON envelope on stdout; progress and hints go to stderr

## Commands

### Search & Read

```bash
dy search "keyword"                      # Search videos
dy search "coffee" --sort 最多点赞        # Sort by likes
dy search "scenery" --type atlas         # Search image posts
dy search "creator" --type user          # Search users
dy search "AI" -o results.csv            # Export CSV / JSON / YAML
dy read 1                                # Read 1st cached search result
dy detail AWEME_ID --comments            # Video details + comments
dy comments 1                            # Comments only (Playwright)
```

### Download

```bash
dy dl 1                                  # Download by short index
dy download https://v.douyin.com/xxx     # Download by share URL
dy download 1234567890 --music           # Include background audio
dy dl 1 --list-quality                   # List available resolutions
dy dl 1 -q 1080                          # Download at specific quality
dy dl SEC_USER_ID --user --limit 20      # Batch download a creator's videos
```

### Trending & Live

```bash
dy trending                              # Top 50 hot search
dy trending --count 10 -o hot.json       # Export top 10 topics
dy trending --watch                      # Auto-refresh every 5 minutes
dy live list --count 10                  # List live rooms
dy live info ROOM_ID                     # Room metadata
dy live record ROOM_ID                   # Record stream via ffmpeg
```

### Publish & Interact

```bash
dy publish -t "Title" -c "Description" -v video.mp4
dy publish -t "Title" -c "Description" -i img1.jpg -i img2.jpg
dy publish -t "Title" -v v.mp4 --tags AI --thumbnail cover.jpg --dry-run
dy like 1 && dy fav 1 && dy comment 1 -c "Nice!"
```

### Profile, Analytics & Accounts

```bash
dy me                                    # Active login state
dy profile SEC_USER_ID --posts           # Creator profile & videos
dy analytics --json-output               # Creator dashboard metrics
dy login                                 # QR login
dy login --browser                       # Import browser cookies
dy status --json-output                  # Auth status JSON
dy account list                          # List isolated account cookies
```

### Aliases

| Short | Command | | Short | Command |
|-------|---------|---|-------|---------|
| `dy s` | `search` | | `dy r` / `dy read` | `detail` |
| `dy dl` | `download` | | `dy t` | `trending` |
| `dy pub` | `publish` | | `dy fav` | `favorite` |
| `dy cfg` | `config` | | `dy acc` | `account` |

## Agent-friendly structured output

Nearly every command supports `--json-output`: stdout carries **exactly one JSON envelope** while progress and diagnostics write to stderr, so commands pipe cleanly into `jq` or AI Agents (Claude Code, Codex, Cursor, OpenClaw):

```bash
dy trending --count 5 --json-output | jq '.data[].word'
dy search "AI" --json-output | jq '.data.data[0].aweme_info.aweme_id'
dy detail 1 --comments --json-output     # Short index is cached even under --json-output
dy status --json-output | jq '.data.authenticated'
```

```json
{ "ok": true,  "schema_version": "1", "data": ... }
{ "ok": false, "schema_version": "1", "error": { "code": "not_authenticated", "message": "..." } }
```

Failures exit with code 1 and a fixed `error.code` (`not_authenticated`, `invalid_argument`, `api_error`, `playwright_error`, etc.). See [SCHEMA.md](./SCHEMA.md) for the full contract and [SKILL.md](./SKILL.md) / [docs/claude-code-integration.md](./docs/claude-code-integration.md) for Agent Skill setup.

## Configuration

| Path | Purpose |
|------|---------|
| `~/.dy/config.json` | Global settings |
| `~/.dy/cookies/<account>.json` | Per-account cookie storage |
| `~/.dy/index_cache.json` | Short-index cache from the last search |
| `~/Downloads/douyin` | Default download folder |

```bash
dy config set api.proxy http://127.0.0.1:7897
dy config set playwright.headless true
dy config set default.download_dir ~/Videos/douyin
dy config show
```

## Architecture

| Engine | Used for | Technology |
|--------|----------|------------|
| **API Client** | Search, download, trending, live, profiles | `httpx` + Web API (`X-Bogus` signing) |
| **Playwright** | Login, publish, comments, analytics, interactions | Chromium browser automation |

## Platform Support

macOS ✅ &nbsp; Linux ✅ &nbsp; Windows ✅ (CI tested on Python 3.10 & 3.12).

## Choosing Between `dy-cli` and Freepost

| Use Case | Recommended Tool |
|----------|------------------|
| Local Douyin search, Top 50 hot board, watermark-free downloads, live recording | **`dy-cli` (this repo)** — MIT open source, local CLI ready in 1 minute |
| 22-platform publishing (Douyin + Xiaohongshu + WeChat Channels + TikTok + YouTube + X), multi-account isolation, free Desktop + optional `$5/acct/mo` 24/7 Cloud Hosting Seats, Remote OAuth 2.1 MCP (13 core Free / 29 Pro tools) & hard draft-only approval | **[Freepost](https://freepost.io/channels/douyin)** ([6 Best Douyin Automation Alternatives](https://freepost.io/alternatives/douyin-mcp) · [freepost-agent](https://github.com/Youhai020616/freepost-agent)) |

## Disclaimer

This project interacts with Douyin web endpoints and browser automation. It is in **Alpha** and intended for research and personal learning. Follow Douyin's terms of service; use at your own risk.

## License

[MIT](./LICENSE)

## 🔗 Ecosystem

| Project | Description |
|---------|-------------|
| [redbook-cli](https://github.com/Youhai020616/xiaohongshu) | Xiaohongshu CLI (MCP + CDP dual-engine) |
| [stealth-cli](https://github.com/Youhai020616/stealth-cli) | Camoufox-based stealth browser CLI |
| [stealth-x](https://github.com/Youhai020616/stealth-x) | X/Twitter CLI |
| [AgentMind](https://github.com/Youhai020616/Agentmind) | Self-learning memory system for AI agents |
| [Freepost](https://freepost.io/channels/douyin) | 22-platform AI social publishing workbench (Desktop + isolated Cloud browsers) |
| [freepost-agent](https://github.com/Youhai020616/freepost-agent) | Official Freepost CLI, remote MCP server (13 core / 29 Pro tools) & Agent Skill |
