# dance-scheduler

## Overview
Next.js dance studio management app. Replaced a legacy Access database + Excel scheduling.

## Stack
- Next.js (App Router), shadcn/ui, Prisma ORM
- SQLite (per-studio), PostgreSQL-ready
- Private GitHub: Sam-R89/dance-scheduler

## Status
- Phase 1-4: Complete ✅
- Phase 5 (Multi-Tenancy): Complete ✅
- Phase 6 (Billing): Next

## Dev Server
- Port 3099
- Branch: master (ahead 3 commits from origin)

## Details
- Auth: NextAuth.js
- Schedule, terms, students, rooms, teachers, classes management
- XLSX import/export, iCal export
- Phase 5 added: per-studio SQLite files (`prisma/data/studio-{id}.db`), session-based Prisma client via `getStudioContext()`
