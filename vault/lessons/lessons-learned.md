# Lessons Learned

## OpenClaw / Infrastructure
- Telegram IPv6 issue: `OPENCLAW_TELEGRAM_DISABLE_AUTO_SELECT_FAMILY=1` env var does NOT persist through systemd restarts — must be set in service config, not just shell
- WSL2 networking: External API calls (Brave Search) may be IP-blocked or rate-limited differently than on bare metal
- Google OAuth in WSL2: Keyring needs `GOG_KEYRING_PASSWORD` env var set — without it, the browser-based OAuth flow fails silently
- Proxmox token: `root@pam!Openclaw=<token>` format — note the `!` not `@`
- Credentials directory: `/home/sam/.openclaw/credentials/` should be mode 700 (group-writable is a security risk)
- Ollama runs on Windows host, not in WSL2 — reachable at `http://172.31.0.1:11434/v1` from WSL2

## Model Notes
- MiniMax-M2.7: context window 204,800 tokens. Reserve 40K tokens before compaction triggers.
- M2.7 responds better with explicit intent ("why") and concrete examples
- Compaction memory flush: silent turn writes durable notes before auto-compaction fires
- Context pruning (cache-ttl, 5m) trims old tool results — reduces cacheWrite costs

## Session / Memory
- HEARTBEAT.md controls proactive checks — edit to add/remove periodic tasks
- Daily notes: `memory/YYYY-MM-DD.md` — raw logs
- MEMORY.md: curated long-term memory
- Chat history is not memory — if it's not in a file, it doesn't exist next session
- After 3 failed attempts at the same problem: step back and reassess approach
