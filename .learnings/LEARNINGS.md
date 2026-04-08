# LEARNINGS.md — KingClaw Curated Learnings

_Last updated: 2026-03-22_

## Format
```
## [LRN-YYYYMMDD-XXX] category

**Logged:** ISO timestamp
**Status:** pending | promoted | resolved
**Area:** behavior | config | workflow | tool

### Summary
One-line description

### Details
Full context — what happened, what was wrong, what's correct

### Suggested Action
Specific fix or improvement
---
```

## Active Learnings

_(Log new learnings above this line as they occur)_

### [LRN-20260322-001] config

**Logged:** 2026-03-22T05:22:00Z
**Status:** pending
**Area:** infra

### Summary
Telegram IPv6 media download issue cannot be fixed with env vars alone in WSL2

### Details
Tried setting `OPENCLAW_TELEGRAM_DISABLE_AUTO_SELECT_FAMILY=1` as env var and in gateway config — the issue persisted. The problem is that WSL2's networking stack handles IPv6 differently, and the Telegram file fetch always tries IPv6 first and fails.

### Suggested Action
Workaround: send images as file paths rather than URLs. Do not attempt to fix with env vars — the real fix would require changing WSL2 network configuration at the Windows level.

---
