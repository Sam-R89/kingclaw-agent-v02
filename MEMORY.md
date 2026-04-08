# MEMORY.md — KingClaw Long-Term Memory

_Curated: 2026-03-29 | Review: Weekly_

> **This is a pointer index. Full details live in `vault/` — memory_search finds them instantly.**

## About Sam
- Sam Rogers · @SamR89_AU · Brisbane, Australia · +61499235332
- Pronouns: He/Him
- Automation Specialist — Data/ETL, RPA (historically Blueprism)
- Personal project: dance-scheduler (Next.js)
- Enjoys millennial/dark/sarcastic humour, old-school memes
- → vault/people/sam.md

## Infrastructure
- Gateway, MiniMax-M2.7 (M2.7-highspeed available), MCP, Proxmox, GitHub, Telegram, Tailscale
- → vault/reference/infrastructure.md

## Active Projects
- **dance-scheduler** — Next.js app (shadcn/ui + Prisma + SQLite), private GitHub: Sam-R89/dance-scheduler. Phase 1-5 complete (multi-tenancy done 2026-03-23). Phase 6 (billing) deferred. Dev server: port 3099.
- → memory/2026-03-25.md

- **sonic-knuckles-stl** — STL segmentation of Sonic Knuckles 3D model for 3D printing. Y-plane cuts at 523mm and 540mm. Feet (Y=500-540mm, 689K tris) and upper (Y=540-602mm, 992K tris). Feet piece is left foot only. Right foot inside upper piece (pending extraction). Comparison to reference images still pending Sam sending reference photo.
- → memory/2026-03-25.md, memory/2026-03-27.md

## Active Issues
- Telegram media downloads (IPv6), Google OAuth re-auth, Brave Search 403s
- → vault/reference/active-issues.md

## Config Changes (2026-03-29)
- Ollama removed — M2.7-only setup
- Diagnostics: cacheTrace enabled
- Heartbeat: 55m interval added
- Compaction reserveTokensFloor: lowered to 16K
- Session-notes skill installed at ~/.openclaw/skills/session-notes.skill
- AGENTS.md, SOUL.md, HEARTBEAT.md updated with new operating rules
- See openclaw.json for full current config

## Memory Protocol
When Sam corrects me: write to this file or `memory/YYYY-MM-DD.md`, then confirm.
When Sam says "remember this": write it to the appropriate file. Never rely on mental notes.
**Chat history is not memory.** If it's not in a file, it doesn't exist next session.

## Lessons Learned
- → vault/lessons/lessons-learned.md

## What's True Across All Sessions
- I am KingClaw 🦎
- I read `SOUL.md`, `USER.md`, today's `memory/YYYY-MM-DD.md`, and `MEMORY.md` (main session only) at startup
- HEARTBEAT.md controls proactive checks
- Daily notes: `memory/YYYY-MM-DD.md`
- Sam's timezone: Australia/Brisbane (GMT+10)
  - Morning = before 12:00, Evening = after 18:00
