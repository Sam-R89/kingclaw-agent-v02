# WARM Memory — User Preferences & Stable Config

_Updated: 2026-03-23_

## Sam
- Name: Sam Rogers · @Sam-R89_AU · Brisbane, Australia · +61499235332
- Timezone: Australia/Brisbane (GMT+10)
- Preferred contact: Telegram (mostly), webchat

## Infrastructure
- Gateway: ws://127.0.0.1:18789 (local loopback) — accessible via Tailscale
- Ollama: http://172.31.0.1:11434 (qwen-coder, qwen, llama, qwen-large available)
- MiniMax-M2.7: primary model (204,800 token context)
- Dev server: dance-scheduler on port 3099
- GitHub: Sam-R89 (private repos)

## OpenClaw Config
- Context window: 204,800 tokens (MiniMax-M2.7)
- Compaction: safeguard mode, memory flush enabled at soft threshold
- Heartbeat: 30 minutes (workspace-level HEARTBEAT.md)
- Cronjobs: 2 active — both currently disabled by Sam

## Preferences
- Compact proactively — don't wait for context to fill
- Commit after each completed sub-task (small, descriptive messages)
- When context >75%: compact before continuing
- Prefer: concise replies, direct answers, actionable next steps
