<!-- agent-entry: read AGENTS.md -->
# Copilot instructions

Read and follow [AGENTS.md](../AGENTS.md) at the repo root.

- Integrating BlitzHash Self-Host Supabase Kit into a project: do every numbered step of the integration procedure, through the Definition of done. Do not stop after setup: pass doctor, wire the app via env vars (no secrets in browser code), take a first backup, report day-2 commands.
- Working on this repo: `npm test` and `make shellcheck`.

---
Follow AGENTS.md in the repository root.

This kit wraps the official Supabase Docker self-host (Apache-2.0 upstream, fetched at a pinned tag). BlitzHash adds Edge Functions Admin, Glances, Dozzle, and IDE rules. Not affiliated with Supabase.

Never commit `.env` or `.env.functions`. Never place SERVICE_ROLE_KEY / SUPABASE_SECRET_KEY in frontend code. Prefer RLS with the anon/publishable key.
