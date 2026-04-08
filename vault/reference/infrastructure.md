# Sam's Infrastructure

## Gateway & Access
- **OpenClaw gateway:** `ws://127.0.0.1:18789` (WSL2 loopback)
- **Gateway token:** stored in `~/.openclaw/openclaw.json`
- **Tailscale:** Sam11-PC @ `100.119.107.73` (online, mode: serve)
- **Funnel URL:** `https://sam11-pc.tail45ca5c.ts.net`

## Model (Primary)
- **MiniMax-M2.7** via minimax-portal (OAuth)
- Context: 204,800 tokens | Max output: 8,192 tokens
- Reasoning: enabled
- M2.7-highspeed variant: available (same quality, faster — worth testing)

## Local Models (Ollama — Windows Host)
Ollama server: `http://172.31.0.1:11434/v1`

| Model | Context | Best For |
|-------|---------|----------|
| `qwen2.5-coder:7b` | 32K | Coding tasks |
| `qwen3.5:9b` | 8K | Daily driver / fast tasks |
| `llama3.1:8b` | 128K | General reasoning / fallback |
| `qwen3:30b-a3b` | 8K | Complex tasks (slow, capable) |
| `llama3.2:latest` | 128K | Lightweight tasks |
| `nomic-embed-text:latest` | — | Vector embeddings for memory search |

## MCP Servers
- **MiniMax** (`minimax-coding-plan-mcp`): web_search, understand_image
  - Via: `uvx /home/linuxbrew/.linuxbrew/bin/uvx`
  - API key: `~/.mcporter/mcporter.json` (plaintext — Sam aware)
  - Base: `https://api.minimax.io`
- **Brave Search**: web search (403 issues in WSL2 — use MiniMax web_search as primary)

## External Services
- **Proxmox VE:** `https://192.168.86.150:8006`
  - Token: `root@pam!Openclaw=<token>` (note `!` not `@`)
- **Google Workspace:** `sam.rogers6@gmail.com` via `gogcli`
  - Status: likely needs re-auth | Keyring password: `samr`
- **GitHub:** `Sam-R89` | `gh` authenticated (HTTPS), private repos preferred
  - Scopes: gist, read:org, repo, workflow
- **Telegram:** @SamR89_AU | Bot token in openclaw.json

## Skills
Installed: coding-agent, discord, gemini, gh-issues, github, gog, healthcheck, mcporter, node-connect, obsidian, openai-whisper, skill-creator, tmux, video-frames, weather, wacli + 40+ more
MCP: MiniMax (web_search, understand_image), mcporter
