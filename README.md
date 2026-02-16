# 🦞 ClawBot

A self-hosted AI agent powered by [OpenClaw](https://openclaw.ai) — running locally on Arch Linux with Google Gemini as the backing model.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Security](#security)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Overview

ClawBot is a personal AI agent setup using the OpenClaw framework. It runs as a local gateway service via systemd, with a web-based Control UI for management. The agent uses **Google Gemini CLI OAuth** for authentication and the `gemini-3-pro-preview` model for inference.

### Key Features

- 🏠 **Fully local** — runs on `127.0.0.1:18789`, no cloud hosting required
- 🔒 **Sandboxed execution** — powered by [bubblewrap](https://github.com/containers/bubblewrap) for process isolation
- 🤖 **Gemini-powered** — uses `google-gemini-cli/gemini-3-pro-preview` as the default model
- 🔄 **Systemd-managed** — persistent daemon with lingering enabled
- 🌐 **Web UI** — browser-based Control UI for interaction and management

## Prerequisites

| Dependency | Version | Purpose |
|---|---|---|
| [Node.js](https://nodejs.org) | `>= 25.x` | OpenClaw runtime |
| [npm](https://www.npmjs.com) | `>= 11.x` | Package management |
| [bubblewrap](https://github.com/containers/bubblewrap) | `>= 0.11` | Sandbox / process isolation |
| systemd | — | Service management |

> **Note:** This setup is documented for **Arch Linux**. Adapt package manager commands for other distributions.

## Installation

### 1. Install system dependencies

```bash
sudo pacman -S nodejs npm bubblewrap
```

### 2. Install OpenClaw globally

```bash
sudo npm install -g openclaw@latest
```

### 3. Run the onboarding wizard

```bash
openclaw onboard --install-daemon
```

During onboarding, select the following options:

| Prompt | Selection |
|---|---|
| Onboarding mode | Manual |
| Setup type | Local gateway (this machine) |
| Workspace directory | `~/.openclaw/workspace` |
| Model/auth provider | Google |
| Google auth method | Google Gemini CLI OAuth |
| Default model | `google-gemini-cli/gemini-3-pro-preview` |
| Gateway port | `18789` |
| Gateway bind | Loopback (`127.0.0.1`) |
| Gateway auth | Token |

### 4. Run the security audit

```bash
openclaw security audit --fix
```

## Configuration

The main configuration file is located at:

```
~/.openclaw/openclaw.json
```

### Important paths

```
~/.openclaw/
├── openclaw.json                  # Main configuration
├── workspace/                     # Agent workspace
├── sandboxes/                     # Sandbox environments
├── agents/
│   └── main/
│       ├── agent/
│       │   └── auth-profiles.json # Auth profiles
│       └── sessions/
│           └── sessions.json      # Session data
└── credentials/                   # Stored credentials
```

### Editing the config

Use a text editor to modify `~/.openclaw/openclaw.json`. The file uses **JSON5** format — be careful with trailing commas and quotes.

> **⚠️ Warning:** Invalid JSON5 will prevent the gateway from starting. Always validate after editing:
> ```bash
> openclaw gateway restart
> ```
> If parsing fails, restore from the backup at `~/.openclaw/openclaw.json.bak`.

## Security

OpenClaw is a powerful tool that can read files and run actions. Follow these best practices:

- ✅ Use **pairing/allowlists** and **mention gating**
- ✅ Run in a **sandbox** with **least-privilege** tools
- ✅ Keep **secrets out** of the agent's reachable filesystem
- ✅ Use the **strongest available model** for bots with tools
- ✅ Run security audits regularly:

```bash
openclaw security audit --deep
openclaw security audit --fix
```

### Sandbox status

Check the current sandbox configuration:

```bash
openclaw sandbox explain
```

The default sandbox policy:
- **Allowed tools:** `exec`, `process`, `read`, `write`, `edit`, `apply_patch`, `image`, `sessions_*`, `subagents`
- **Denied tools:** `browser`, `canvas`, `nodes`, `cron`, `gateway`, and all channel tools

## Usage

### Start the gateway

```bash
# The gateway runs as a systemd user service
systemctl --user start openclaw-gateway.service

# Or restart it
openclaw gateway restart
```

### Access the Web UI

Open the dashboard in your browser:

```bash
openclaw dashboard
```

Or navigate directly to:

```
http://127.0.0.1:18789/
```

### Use the TUI (Terminal UI)

```bash
openclaw tui
```

### Useful commands

```bash
openclaw gateway restart       # Restart the gateway service
openclaw security audit --deep # Deep security audit
openclaw sandbox explain       # Show sandbox configuration
openclaw dashboard             # Open the web dashboard
openclaw tui                   # Terminal-based chat UI
openclaw doctor --fix          # Auto-fix common issues
```

## Troubleshooting

### Config parse errors

If you see `JSON5: invalid character` errors after editing the config:

1. Restore from backup:
   ```bash
   cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
   ```
2. Or run the doctor:
   ```bash
   openclaw doctor --fix
   ```

### Gateway not reachable

```bash
# Check service status
systemctl --user status openclaw-gateway.service

# Restart the service
openclaw gateway restart

# Verify the port is listening
ss -tlnp | grep 18789
```

### Systemd lingering

If the gateway stops when you log out:

```bash
loginctl enable-linger $(whoami)
```

## License

This project is for personal use. OpenClaw is licensed under its own terms — see [openclaw.ai](https://openclaw.ai) for details.

---

<p align="center">
  <em>Built with 🦞 OpenClaw on Arch Linux</em>
</p>
# ClawBot-Arch
