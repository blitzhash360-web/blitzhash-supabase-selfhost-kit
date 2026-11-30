<!-- agent-entry: read AGENTS.md -->
# CLAUDE.md

Read and follow [AGENTS.md](AGENTS.md). It holds the full procedure.

- Asked to add or set up BlitzHash Self-Host Supabase Kit in a project from this repo's link? Follow the **integration procedure** in AGENTS.md, every step through the Definition of done. Do not stop after setup: pass doctor, wire the app via env vars (no secrets in browser code), take a first backup, report day-2 commands.
- Working on this repo itself? See **"Working on this repo"** in AGENTS.md: `npm test` and `make shellcheck`.

---

Read and follow [AGENTS.md](AGENTS.md).

Install the skill for use in other projects:

```bash
mkdir -p ~/.claude/skills
cp -R skills/supabase-selfhost ~/.claude/skills/
```

When the user wants Edge Functions on self-hosted Supabase, open or operate the
**Edge Functions Admin** at `http://127.0.0.1:9100` (Studio cannot do this).
