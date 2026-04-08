# COLD Memory — Archive & Historical

_Archived: 2026-03-23_

## Projects

### dance-scheduler
- Next.js 15 + shadcn/ui + Tailwind + Prisma + SQLite
- Private GitHub: Sam-R89/dance-scheduler
- Phases 1-4: complete
  - Phase 1: Foundation, auth, algorithm
  - Phase 2: CRUD, Excel import, scheduling API
  - Phase 3: Visual timetable UI (drag-drop, draft/publish, versions)
  - Phase 4: PNG/iCal/Excel export, responsive design
- Phase 5: multi-tenancy (done 2026-03-23) — per-studio Prisma clients
- Phase 6: Stripe billing (deferred)
- Design: 8.5/10 production-ready (MiniMax image MCP validation)

## Known Issues
- Telegram group policy: allowlist empty — all group messages dropped
- Credentials dir mode: 775 flagged by security audit (needs fix)
- Memory embedding: no vector provider — FTS search not working

## Infrastructure History
- Proxmox setup: noted previously, details in vault/
- Tailscale: sam11-pc.tail45ca5c.ts.net
- Gateway auth: token mode
