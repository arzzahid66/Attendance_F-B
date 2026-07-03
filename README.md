# Office Attendance POC

A proof-of-concept employee attendance system that verifies physical office
presence via the office's public IP address, backed by random interactive
"are you here" checks throughout the day.

**Stack:** FastAPI + SQLAlchemy 2.0 (async) + asyncpg + Alembic + APScheduler
on the backend, Neon Postgres for storage, and a React + Vite PWA frontend.

## Project structure

```
office_attendance/
  backend/
    app/                 FastAPI app, models, routers, services
    alembic/              DB migrations
    seed.py               Demo data seeder
    requirements.txt
    .env.example / .env
  frontend/
    src/
      pages/               Employee screens (Today, History, WFH)
      pages/admin/         Admin screens (Dashboard, Employees, Networks, WFH, Reports, Flagged)
      components/          Layout, CheckBanner
      hooks/               useHeartbeat
    vite.config.js         vite-plugin-pwa + dev proxy to backend
```

## Prerequisites

- Python 3.11+
- Node 18+
- A Neon Postgres connection string

## 1. Backend setup

```bash
cd backend
python -m venv venv
source venv/Scripts/activate      # Windows Git Bash; use venv\Scripts\activate.bat on cmd.exe
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | Neon connection string (psycopg-style is fine — `postgresql://...?sslmode=require&channel_binding=require`. The app normalizes it for asyncpg and always connects over SSL.) |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Hardcoded admin login. No signup flow for admin — the account is upserted from these env vars on every backend startup. |
| `JWT_SECRET` | Random secret for signing JWTs. Generate one with `python -c "import secrets; print(secrets.token_hex(32))"`. |
| `ACCESS_TOKEN_EXPIRE_HOURS` / `REFRESH_TOKEN_EXPIRE_DAYS` | Token lifetimes. |
| `TRUST_PROXY` | Set `true` only if FastAPI sits behind a reverse proxy that sets `X-Forwarded-For`. When `false`, the server uses the raw socket IP. |
| `DEV_MODE` | Enables `/api/debug/*` endpoints and allows local/private IPs (e.g. `127.0.0.1`) to be registered as office networks, so the whole flow works on localhost. **Turn this off in anything resembling production.** |
| `DISPLAY_TIMEZONE` | IANA timezone used to display dates/times and to schedule the daily jobs (default `Asia/Karachi`). |
| `RANDOM_CHECK_WINDOW_START` / `_END` | Daily window random checks are scheduled within (default `10:00`-`17:00`). |
| `RANDOM_CHECKS_PER_DAY` | How many random checks per employee per day (default 4). |
| `CHECK_RESPONSE_WINDOW_MINUTES` | How long an employee has to respond to a check before it's missed (default 15). |
| `MAX_DEVICES_PER_USER` | Device cap per employee before the oldest is auto-revoked (default 2). |
| `CORS_ORIGINS` | Comma-separated list of allowed frontend origins. |

Run the initial migration against Neon:

```bash
alembic upgrade head
```

Seed two demo employees + today's random checks:

```bash
cd ..                     # project root
python -m backend.seed
```

This creates `aisha@example.com` and `bilal@example.com`, both with password
`test1234` and status `active` (no admin approval needed for these two), and
generates today's random checks so you can demo immediately.

Start the API:

```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

The admin account (from `ADMIN_EMAIL`/`ADMIN_PASSWORD`) is created/updated
automatically on startup.

## 2. Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Vite proxies `/api/*` to `http://127.0.0.1:8000` in dev (see
`vite.config.js`), so open **http://localhost:5173** and the app talks to
your local backend automatically.

## 3. Single-service production build

In dev, frontend and backend run as two separate servers. For deployment,
`backend/app/main.py` already serves the built frontend when
`frontend/dist` exists, so the whole app ships as **one service, one URL**:

```bash
cd frontend
npm run build          # outputs to frontend/dist
```

Once that exists, starting the backend (`uvicorn app.main:app`) serves the
PWA at `/`, static assets at `/assets/*`, and the API at `/api/*` — no CORS
configuration needed since it's all same-origin. Deep links (e.g.
`/admin/networks`) fall back to `index.html` so client-side routing works on
a hard refresh too.

## 4. Deploying live (Render, free tier)

The repo includes a multi-stage `Dockerfile` at the project root (builds the
frontend with Node, then runs it inside the Python backend image), so this
works on any Docker-based host — Render is used here because it has a free
tier, automatic HTTPS, and a simple "connect a repo" flow.

**Important:** this system authenticates presence by the office's real public
IP. Deploying to any internet-reachable host works fine for that — the
server just sees whatever IP a request actually came from, same as any
website. Just make sure `TRUST_PROXY` and `DEV_MODE` are set correctly (below).

### Steps

1. **Push this repo to GitHub** (Render deploys from a connected repo):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/<you>/office-attendance.git
   git push -u origin main
   ```
   (`.env` is already gitignored — never commit real credentials.)

2. **Create a new Web Service on Render**: New → Web Service → connect the
   repo → Render will detect the root `Dockerfile` automatically (Runtime:
   Docker). Leave build/start commands blank — they come from the
   `Dockerfile`'s `CMD`, which runs `alembic upgrade head` then starts
   Uvicorn on Render's `$PORT`.

3. **Set environment variables** on the Render service (Settings →
   Environment), same keys as `.env.example`, with these production values:

   | Variable | Production value |
   |---|---|
   | `DATABASE_URL` | Your Neon connection string |
   | `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Real admin credentials |
   | `JWT_SECRET` | A fresh random secret — generate with `python -c "import secrets; print(secrets.token_hex(32))"` |
   | `TRUST_PROXY` | `true` — Render terminates TLS and proxies to your container, setting `X-Forwarded-For` |
   | `DEV_MODE` | `false` — disables `/api/debug/*` and stops accepting local/private IPs as office networks |
   | `DISPLAY_TIMEZONE` | `Asia/Karachi` (or your office's zone) |
   | `CORS_ORIGINS` | Not needed once served same-origin, but harmless to leave as-is |

4. **Deploy.** Render builds the Docker image and gives you an HTTPS URL
   like `https://office-attendance.onrender.com`. That's now installable as
   a PWA on phones (HTTPS is required for the service worker).

5. **Register the real office IP**: from inside the office, sign in as
   admin at the live URL → Admin → Networks → "Add my current IP as office
   network". Because `DEV_MODE=false` now, this only accepts a real public
   IP — exactly what you want, since the server sees your office's actual
   egress IP through Render's proxy the same way any external site would.

6. **Optional custom domain**: Render → Settings → Custom Domains, point a
   subdomain (e.g. `attendance.yourcompany.com`) at it via CNAME — free
   HTTPS cert is issued automatically.

7. Share the URL with your office. Everyone signs up from their phone (PWA
   installable via "Add to Home Screen"), you approve them from Admin →
   Employees, and they're live.

**Free-tier caveat**: Render's free web services spin down after inactivity
and cold-start on the next request (10-30s), and the APScheduler jobs (daily
random checks, nightly resolution) only run while the process is alive — a
free instance idling overnight could miss its `00:05`/`23:55` jobs. For real
daily use, a paid "always-on" instance (or Railway/Fly.io equivalent) avoids
that; the free tier is fine for an initial trial/demo with your team.

## Test walkthrough: one full fake day

This exercises the entire flow locally using `DEV_MODE=true` and
`127.0.0.1` as a stand-in office IP.

1. **Sign in as admin** at http://localhost:5173 with `ADMIN_EMAIL` /
   `ADMIN_PASSWORD`.
2. **Register your local IP as an office network**: Admin → Networks →
   "Add my current IP as office network". This adds `127.0.0.1` (or your
   detected IP) as an active office network — only possible because
   `DEV_MODE=true`.
3. **Approve the seeded employees** (if not already active): Admin →
   Employees → Approve, for `aisha@example.com` and `bilal@example.com`.
   (They're seeded as `active` already, so this step is only needed for a
   fresh signup — try Sign up on the login screen to see the pending-approval
   flow.)
4. **Sign in as an employee** in a separate browser/incognito window with
   `aisha@example.com` / `test1234`.
5. **Check in**: Today tab shows the detected IP and whether it matches an
   office network, then tap **Check In**. Mode becomes `office`.
6. While the tab stays open, the app sends a **heartbeat** every 10 minutes
   (and immediately on load / whenever the tab regains focus), which keeps a
   rolling "last seen" timestamp.
7. **Trigger a random check immediately** instead of waiting for the
   scheduled window (admin token, `DEV_MODE` only):
   ```bash
   curl -X POST http://127.0.0.1:8000/api/debug/trigger-check/<employee_id> \
     -H "Authorization: Bearer <admin_access_token>"
   ```
   (Get `<employee_id>` from `GET /api/admin/employees`.) Within 60 seconds
   the employee's app shows the **"Verify your presence"** banner — tap
   **"I'm here"** to pass it.
8. **Check out** explicitly via the button, or leave it — the nightly job
   fills in `check_out` from the last matched heartbeat if you forget.
9. **See it on the admin side**: Admin → Dashboard shows the live check-in
   status; Admin → Reports → pick the current month → Load report shows the
   day counted once resolved.
10. **Simulate the nightly jobs** without waiting for `00:05`/`23:55`
    (everything is UTC/`Asia/Karachi`-aware, so real-time testing means
    waiting for actual clock time otherwise):
    ```bash
    cd backend && source venv/Scripts/activate
    python -c "
    import asyncio
    from app.database import AsyncSessionLocal
    from app.nightly_service import sweep_missed_checks, apply_checkout_fallback, resolve_day
    from app.timeutil import today_local

    async def main():
        async with AsyncSessionLocal() as db:
            await sweep_missed_checks(db, today_local())
            await apply_checkout_fallback(db, today_local())
            resolved = await resolve_day(db, today_local())
            print('resolved', resolved, 'days')

    asyncio.run(main())
    "
    ```
    With 3+ passed checks and a check-in, the day stays `office`/`wfh`
    (verified). With some activity but fewer than 3 passed checks, it
    becomes `flagged` (never auto-`absent`). With zero activity and no
    approved WFH, it becomes `absent`.
11. **WFH flow**: as an employee, WFH tab → submit a request for tomorrow →
    sign in as admin → WFH tab → Approve. On an approved WFH day, check-in
    succeeds from any IP and random checks pass on response alone (IP is
    not checked).
12. **Flagged days**: Admin → Flagged shows any day resolved as `flagged`,
    with a form to set the final mode + note.

## Notes

- All timestamps are stored in UTC and displayed in `DISPLAY_TIMEZONE`
  (default `Asia/Karachi`).
- The PWA (`vite-plugin-pwa`) caches the app shell only — API responses are
  never cached, so attendance data is always fresh.
- Random checks and heartbeats are delivered by polling while the app is
  open (`GET /api/checks/pending` every 60s, heartbeat every 10 minutes).
  Web Push is intentionally out of scope for this POC — see the `TODO(push)`
  comment in `frontend/src/components/CheckBanner.jsx` for where it would
  slot in.
- Device binding is simplified for the POC: each login without a valid
  `X-Device-Token` registers a new device (max `MAX_DEVICES_PER_USER`,
  oldest auto-revoked past that, logged to `audit_logs`).
