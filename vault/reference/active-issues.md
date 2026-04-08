# Active Issues

| Issue | Status | Notes |
|-------|--------|-------|
| Memory embeddings | **UNRESOLVED** | No embedding provider — keyword-only FTS active. No API key available (OpenAI/Gemini/Voyage/Mistral/Ollama all unavailable). |
| Google OAuth | **LIKELY NEEDS RE-AUTH** | Last auth: Mar 12. Keyring password: `samr`. Run `gog auth add sam.rogers6@gmail.com`. |
| Brave Search 403s | **WORKAROUND ACTIVE** | WSL2 IP blocked — MiniMax MCP web_search primary fallback. |
| Telegram media uploads | **WORKAROUND ACTIVE** | GIF/animation uploads return HTTP 413 — send as PNG or file path instead. |
| dance-scheduler dev server | **NOT RUNNING** | Port 3099 not listening. Needs `npm run dev` in project dir. |