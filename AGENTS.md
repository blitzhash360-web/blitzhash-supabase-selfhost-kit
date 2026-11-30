# AGENTS.md — BlitzHash Self-Host Supabase Kit

Instructions for AI coding agents (Cursor, Claude Code, Codex, Windsurf/Devin, Copilot, Google Antigravity, Qoder, and others) operating this kit or a project that uses the self-hosted instance it creates.

**Not affiliated with Supabase.** Say "for Supabase" / "self-hosted Supabase"; never imply partnership.

**Which case are you in?**

- **You were given this repo's link and asked to self-host Supabase and/or connect an app to it** → follow [Set up the kit and wire an app](#set-up-the-kit-and-wire-an-app), every step, in order.
- **The stack is already running and the user asked for a task** (health, backup, Edge Function, …) → see [Common agent tasks](#common-agent-tasks) and obey the [Non-negotiable safety rules](#non-negotiable-safety-rules).
- **You are working on this repo's own code** → see [Working on this repository](#working-on-this-repository).

---

## Set up the kit and wire an app

**Do not stop after cloning or after `docker compose up`.** The job is done when the stack passes `doctor`, Studio and the companion UIs answer on localhost, the app (if any) reads the URL and publishable key from its env without any secret reaching browser code, a first backup exists, and the user knows the day-2 commands. Finish every step and the [Definition of done](#definition-of-done).

Requirements on the machine that will run Supabase (laptop or VPS): Docker + Docker Compose v2, git, openssl, Node 18+, bash. Not for Railway/Render-style platforms (they do not run Compose with `docker.sock`). Roughly 4 GB RAM free.

### Step 0 — Ground rules (no regressions)

1. Do not install Docker or change system services without the user's OK. If Docker is missing, tell the user and stop at that point.
2. Generated secrets live in `supabase-project/.env` (git-ignored). **Never print, paste or commit them.** Read only the values you need into the app's own git-ignored env file, and only the public ones for browser code.
3. In the app repo: `git status` clean or a new branch; change only env files, the Supabase client init (if it hard-codes a URL/key), and `.env.example` names. Run the app's build/lint/test before and after.
4. Admin UIs (9100, 61208, 8080) stay bound to localhost. Do not expose them publicly without auth + TLS.
5. Destructive commands (`restore`, `down -v`, deleting functions) need an explicit yes.

### Step 1 — Check prerequisites

```bash
docker version && docker compose version     # Compose v2 required
git --version && openssl version && node -v  # Node 18+
free -g 2>/dev/null | head -2                # memory (Linux)
```

### Step 2 — Get the kit (outside the app repo)

```bash
git clone https://github.com/blitzhash360-web/blitzhash-supabase-selfhost-kit.git
cd blitzhash-supabase-selfhost-kit
```

### Step 3 — Run setup

```bash
./setup.sh -y                                            # local: API/Studio on http://localhost:8000
./setup.sh -y --public-url "https://YOUR_DOMAIN_OR_IP"   # VPS with a domain/IP
```

Options: `--ref <tag>` (upstream pin, default in `.env.example`), `--project-dir <dir>`, `--skip-start`. Expected: it fetches the official Supabase `docker/` tree at the pinned tag into `./supabase-project/`, generates secrets, adds the kit overlay, starts Compose, and prints the Studio URL and companion UI URLs. First run pulls images (several minutes).

### Step 4 — Verify the stack

```bash
./bin/blitzhash-supabase doctor          # expect it to end with "doctor finished" and exit 0
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000      # API gateway answers (401/200/404 all mean it is up)
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:9100      # Edge Functions Admin
```

Studio: the URL printed by setup (login details: `./bin/blitzhash-supabase secrets`, shown to the user in their own terminal, not copied into chat or files).

### Step 5 — Wire the app (if there is one)

In the **app** repo:

1. Find how it creates the Supabase client: `grep -rn "createClient\|SUPABASE_URL\|supabase.co" --include=*.{ts,tsx,js,jsx,mjs} src app lib 2>/dev/null`.
2. Set env vars in the app's git-ignored env file (`.env.local` for Next.js, `.env` for Vite, etc.) using the framework's existing variable names, e.g. Next.js `NEXT_PUBLIC_SUPABASE_URL` = `SUPABASE_PUBLIC_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or `…PUBLISHABLE_KEY`) = `SUPABASE_PUBLISHABLE_KEY` or `ANON_KEY` from `supabase-project/.env`. Vite: `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`.
3. Server-only code that needs admin rights uses `SUPABASE_SECRET_KEY` / `SERVICE_ROLE_KEY` in a **non-public** variable (no `NEXT_PUBLIC_`/`VITE_` prefix), and never in a file imported by client code.
4. Add the variable **names** (no values) to `.env.example` if the app has one. If the client hard-codes a `*.supabase.co` URL or key, replace it with the env var.
5. Apply the app's schema: run its migrations against the self-hosted DB the way the project already does (e.g. Supabase CLI with `--db-url`), or ask the user.
6. Run the app's build/lint/test; start it and load a page that reads from Supabase.

### Step 6 — First backup

```bash
./bin/blitzhash-supabase backup          # pg_dump into ./supabase-project/backups/
ls -lh supabase-project/backups/ | tail -2
```

### Step 7 — Report

URLs (Studio, API, Functions Admin 9100, Glances 61208, Dozzle 8080), doctor result, which env vars the app now uses (names only), backup location, and day-2 commands: `up`, `down`, `doctor`, `backup`, `restore <file>` (destructive), `update`. For production exposure, point to [docs/PRODUCTION.md](docs/PRODUCTION.md).

### Definition of done

- [ ] `setup.sh` completed; `doctor` exits 0; API and Functions Admin answer on localhost
- [ ] No secret printed, pasted or committed; `supabase-project/` and env files git-ignored
- [ ] App wired via env vars; browser code uses only the URL + publishable/anon key; app build/tests pass as before
- [ ] First backup created; user told URLs, env var names and day-2 commands

### Troubleshooting

| Symptom | Fix |
|---|---|
| `docker compose` not found | Compose v2 plugin missing; the user installs it (`docker-compose` v1 is not supported). |
| Port 8000/9100 in use | Stop the other service, or change ports in `supabase-project/.env` and re-run `up`. |
| `doctor` fails on a service | `docker compose -f supabase-project/docker-compose.yml ps` and Dozzle (8080) logs for that container. |
| App gets 401 | Wrong key or URL in the app env; re-read `SUPABASE_PUBLIC_URL` and the publishable/anon key. |

### Rollback

App: revert the env/client changes with git. Kit: `./bin/blitzhash-supabase down` stops it; deleting data (`down -v` or removing `supabase-project/`) is destructive and needs an explicit yes after a backup.

---

## What this repo is

1. **`./setup.sh`** — checks Docker, fetches the official Supabase `docker/` tree at a pinned `self-hosted/v*` tag into `./supabase-project/` (gitignored), generates secrets, layers the BlitzHash kit overlay, starts the stack.
2. **Kit overlay** (on by default):
   - **Edge Functions Admin** (`http://127.0.0.1:9100`) — Studio cannot create/edit/deploy Edge Functions or manage their secrets on self-hosted; this UI does.
   - **Glances** (`http://127.0.0.1:61208`) — host CPU/RAM/disk + container stats (LGPL-3.0).
   - **Dozzle** (`http://127.0.0.1:8080`) — live container logs (MIT).
3. **CLI:** `./bin/blitzhash-supabase` — `up`, `down`, `doctor`, `backup`, `restore`, `update`, `secrets`.

## Non-negotiable safety rules

1. Never commit `.env`, `.env.functions`, dumps, or keys. Never print secret values in chat logs.
2. `SERVICE_ROLE_KEY` / `SUPABASE_SECRET_KEY` are **server-only**. Never put them in frontend, mobile apps, or `NEXT_PUBLIC_*`.
3. Prefer `ANON_KEY` / `SUPABASE_PUBLISHABLE_KEY` in browsers. Enforce access with Postgres RLS.
4. Admin UIs bind to localhost by default. Do not publish `9100` / `61208` / `8080` to the internet without auth + TLS.
5. `docker.sock` access (especially RW for Functions Admin Deploy) is root-equivalent for Docker — treat it as sensitive.
6. Before destructive ops (`restore`, `down -v`, deleting functions), confirm with the user.

## Common agent tasks

| User asks | Do this |
|---|---|
| Start self-hosted Supabase | `./setup.sh -y` (first time) or `./bin/blitzhash-supabase up` |
| Is it healthy? | `./bin/blitzhash-supabase doctor` |
| Add an Edge Function | Prefer Functions Admin UI, or create `supabase-project/volumes/functions/<name>/index.ts` then Deploy (restart edge-runtime) |
| Backup DB | `./bin/blitzhash-supabase backup` |
| Wire my app | Read `SUPABASE_PUBLIC_URL` + publishable/anon key from `.env` (do not echo secret key) |
| MCP / IDE DB access | Use `mcp/mcp.json.example` with env vars; read-only role by default |

## Working on this repository

- Node 18.17+ for tests: `npm test`
- ShellCheck: `make shellcheck` (CI runs it)
- Do not vendor/rebrand upstream docker files into git; `scripts/fetch-upstream.sh` pulls them at the pinned ref.
