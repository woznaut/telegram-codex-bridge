<h1 align="center">Telegram Bridge — TritonAI Harness</h1>

<p align="center">
  <strong>Control your TritonAI Harness from Telegram. No terminal. No laptop. Just your phone.</strong>
</p>

<p align="center">
  <a href="https://github.com/woznaut/telegram-codex-bridge/actions/workflows/ci.yml"><img src="https://github.com/woznaut/telegram-codex-bridge/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI"></a>
  <a href="https://github.com/woznaut/telegram-codex-bridge/blob/master/LICENSE"><img src="https://img.shields.io/github/license/woznaut/telegram-codex-bridge" alt="License"></a>
  <a href="https://github.com/woznaut/telegram-codex-bridge/stargazers"><img src="https://img.shields.io/github/stars/woznaut/telegram-codex-bridge?style=flat" alt="GitHub stars"></a>
  <a href="https://github.com/woznaut/telegram-codex-bridge/releases"><img src="https://img.shields.io/github/v/release/woznaut/telegram-codex-bridge?include_prereleases&label=version" alt="Version"></a>
  <img src="https://img.shields.io/badge/node-%E2%89%A524-brightgreen" alt="Node >= 24">
  <img src="https://img.shields.io/badge/platform-linux%20%7C%20macos-blue" alt="Platform">
</p>

---

## The Problem

TritonAI Harness is powerful. But reaching it from your phone through a raw SSH session is awful — no project awareness, no structured feedback, no approval flow. Just a wall of text in a tiny terminal.

## The Solution

This bridge turns Telegram into a **native control surface** for your TritonAI Harness instance. Start sessions, send prompts, review model output, approve tool calls, and manage projects — all from the Telegram app on your phone or desktop.

```mermaid
flowchart LR
  TG["📱 Telegram"] --> BR["🔗 Telegram Bridge"]
  BR --> CX["⚙️ Harness / Codex CLI"]
  CX --> PRJ["📁 Your project files"]
```

## What's New in This Fork

This fork (`woznaut/telegram-codex-bridge`) adds **direct TritonAI Harness support**:

- **Skill-based setup** — install the Telegram skill into TritonAI Harness for a guided, automated setup experience
- **Fully automated workflow** — walks you through bot creation, bridge installation, service setup, and account binding without manual terminal commands
- **launchd (macOS) service management** — runs as a background LaunchAgent that starts when you log in
- **English-first defaults** — the bridge UI defaults to English with all localization patched automatically

## Quick Install

### TritonAI Harness Skill Path (Recommended)

This repo provides a setup skill at `skills/telegram-codex-linker/`. Install it into your TritonAI Harness:

1. Copy the `skills/telegram-codex-linker` directory to your skills path (e.g., `~/.tritonai-harness/codex/skills/telegram/`)
2. Start a new thread and say *"Set up Telegram control for the TritonAI Harness"*
3. Follow the step-by-step guide — you'll only need to:
   - Create a bot via Telegram's BotFather and paste the token
   - Message the bot once to bind your account

Everything else — cloning, building, service setup — is handled automatically.

### Direct Install

```bash
curl -fsSL https://raw.githubusercontent.com/woznaut/telegram-codex-bridge/master/scripts/install-from-github.sh | bash -s -- \
  --pack telegram \
  --telegram-token "<YOUR_BOT_TOKEN>" \
  --project-scan-roots "$HOME/projects:$HOME/work"
```

### Requirements

- An always-on Linux or macOS machine
- An existing [TritonAI Harness](https://tritonai.io) or [Codex CLI](https://codex.new) installation
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))
- Node >= 24 (if building from source)

## Who This Is For

- You already run TritonAI Harness or Codex CLI on a server, desktop, or always-on machine
- You want a cleaner phone workflow than SSH plus tmux
- You prefer self-hosted tools and explicit operator control
- You are okay with a chat UI being the control plane into a high-trust runtime

## What You Get

### Project-Aware Sessions

Run `/new` and **choose your project** before starting. No blind execution, no guessing which directory you're in.

### Runtime Visibility

Watch task progress through clean **runtime cards** instead of terminal noise. Use `/inspect` for details, `/where` for current location.

### Approval Flows in Chat

When the Harness needs your input — approval, questionnaire, or a decision — the bridge renders it as native Telegram UI. No raw protocol messages.

### Rich Input

- Send a **photo/image** and map it to image input
- **Voice messages** can be transcribed when voice input is enabled

### Session Management

Archive, unarchive, rename, and switch between sessions — organized for Telegram but linked to your server projects.

### Full Command Surface

| Command | What it does |
|---------|-------------|
| `/new` | Start a new session with project picker |
| `/sessions` | List and switch between sessions |
| `/resume` | Pick a history session for the current project |
| `/inspect` | Detailed view of current activity |
| `/interrupt` | Stop a running task |
| `/review` | Review changes in current session |
| `/rollback` | Undo changes |
| `/model` | Switch models and reasoning effort |
| `/plan` | Toggle plan mode |
| `/compact` | Compact conversation context |
| `/browse` | Read-only file browser |
| `/plugins` `/apps` `/mcp` | Manage extensions |

## How It Works

```
You (Telegram) → Bridge (on your machine) → Harness app-server → your project files
```

- **Telegram** is the control surface
- **Bridge** translates between Telegram UX and the Harness protocol
- **Harness / Codex CLI** remains the execution engine
- Everything runs on **your machine** — self-hosted, single-user, high-trust

## What It Is Not

- Not a second Harness — it controls your existing one
- Not a multi-user team bot — it's a personal remote control
- Not a fake terminal in chat — it's a proper native UI
- Not a provider layer — your Harness config handles that

## After Install

The `ctb` CLI manages your bridge:

```bash
ctb service run         # Start the bridge
ctb status              # Health check
ctb authorize pending   # Bind your Telegram account (one-time)
ctb doctor              # Run diagnostics
ctb update              # Self-update
```

Service management is built in — systemd on Linux, LaunchAgent on macOS.

## Repo Structure

```
skills/telegram-codex-linker/SKILL.md   — Automated setup, repair, and rebind workflow
scripts/                                — Install scripts (direct and skill-based)
src/                                    — Bridge application source
docs/                                   — Documentation
```

## Development

```bash
npm ci                  # Install dependencies
npm run check           # Type-check
npm run test            # Run tests
npm run build           # Build
npm run dev             # Dev mode with hot reload
```

## License

Released under the [MIT License](LICENSE).

## Documentation

- [`docs/INDEX.md`](docs/INDEX.md) — canonical documentation router
- [`docs/product/README.md`](docs/product/README.md) — current product behavior
- [`docs/architecture/README.md`](docs/architecture/README.md) — runtime shape and code organization
- [`docs/operations/README.md`](docs/operations/README.md) — admin reference
- [`AGENTS.md`](AGENTS.md) — for coding agents working in this repo

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md), keep the scope tight, and update the matching docs when behavior changes.

## Credits

This project is a fork of [InDreamer/telegram-codex-bridge](https://github.com/InDreamer/telegram-codex-bridge) by VainProphet, adapted for the TritonAI Harness ecosystem with skill-based setup, automated workflows, and expanded platform support.

---

<p align="center">
  <strong>Built for the TritonAI Harness community</strong>
</p>
