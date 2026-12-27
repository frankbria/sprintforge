# SprintForge

[![Follow on X](https://img.shields.io/twitter/follow/FrankBria18044?style=social)](https://x.com/FrankBria18044)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Sprint-based project planning that produces plain, macro-free Excel workbooks: formula-driven schedules,
> a conditional-formatting Gantt view, and PERT-based probabilistic estimates.

**Status:** an unfinished MVP, now dormant (Dependabot security updates only since September 2026). Below is
what's built and what isn't. The planning notes are in `docs/` and `claudedocs/`.

## What it does

You set up a project in the web app (a six-step wizard: basics and template, sprint pattern and length, working
days, holiday calendar, feature toggles). The backend then generates an `.xlsx` workbook with
[OpenPyXL](https://openpyxl.readthedocs.io/). Because it uses no macros, it opens without Excel's macro
warnings.

**Built:**

- **Excel generation.** Sprint and date formulas, dependencies, progress, resources, critical path, earned value
  and PERT estimates, from formula templates in `backend/app/excel/components/templates/`. A Gantt view made
  with conditional formatting, and data-validation dropdowns. A hidden metadata sheet records the project ID
  and a checksum.
- **Sprint planning.** Four sprint-naming patterns (YY.Q.#, PI-Sprint, sequential, YY.WW), 1–8 week sprints,
  working days, and US, UK and EU holiday presets plus custom holidays.
- **Monte Carlo on the server.** Upload a workbook with optimistic, most-likely and pessimistic estimates
  (`POST /api/v1/projects/{id}/simulate`). The backend schedules it with CPM, runs a Monte Carlo simulation over
  a triangular duration distribution built from each task's three estimates, stores the result, and returns a results workbook. There are also CCPM buffers and
  resource-constrained scheduling.
- **Projects and dashboard.** Project CRUD, five templates, baselines, analytics and historical metrics, and
  public read-only share links that can be revoked.
- **Notifications.** In-app notifications, plus email over SMTP sent by a Celery worker.

**Not built:**

- **Excel as the source of truth / multi-user sync.** The schema has a `SyncOperation` table, and workbooks
  carry sync metadata, but no code syncs edits back from a workbook into a project, and there's no real-time
  collaboration. The only upload path is the Monte Carlo one above.
- **AI assistance.** There's an `OPENAI_API_KEY` setting, but nothing uses it.
- **Account management in the backend.** Sign-in is NextAuth in the frontend, and the backend verifies its JWTs.
  See the security note below.

> [!CAUTION]
> `frontend/lib/auth.ts` signs people in with two **hard-coded demo accounts** through the email and password
> form, and doesn't check them against the backend. Google and Azure AD sign-in turn on only when their client
> IDs are set. Don't expose a deployment as it stands: anyone who reads this repo can sign in.

## Stack

| Part | Built with |
|---|---|
| Backend | FastAPI, SQLAlchemy (async PostgreSQL), Pydantic, Celery and Redis, OpenPyXL, structlog |
| Frontend | Next.js 15, React 19, TypeScript, TanStack Query, NextAuth, Tailwind CSS |
| Database | PostgreSQL (SQL migrations in `backend/migrations/`) |

## Run it locally

You need Python 3.11+, Node 18+, PostgreSQL and Redis, or Docker.

**With Docker Compose** (`docker-compose.yml`: Postgres, Redis, backend and frontend):

```bash
docker compose up --build
```

**By hand:**

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # DATABASE_URL, REDIS_URL, SECRET_KEY, CORS_ORIGINS, Celery URLs (SMTP_* default to localhost)
python -m app.main              # http://localhost:8000, API docs at /docs
```

```bash
cd frontend
npm install
# There's no .env.example here. Create .env.local with:
#   NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
#   NEXTAUTH_URL=http://localhost:3000
#   NEXTAUTH_SECRET=<random string>
npm run dev                     # http://localhost:3000
```

Email notifications also need a Celery worker running against the same Redis.

## Tests

```bash
cd backend && uv run pytest     # unit and integration tests; the integration tests need PostgreSQL
cd frontend && npm test         # Jest
```

There's no CI: the old workflow is kept as `.github/workflows/ci.yml.old` and doesn't run. Nothing builds,
publishes or deploys when you push. `docker-compose.staging.yml` and `deployment/` hold notes from an earlier
self-hosted staging setup.

## Layout

```
backend/app/
├── api/endpoints/   # auth, projects, excel, excel_workflow, simulation, sharing, analytics, baselines, notifications, historical_metrics
├── excel/           # workbook engine, formula templates, sprint parser
├── services/        # scheduler (CPM, CCPM, Monte Carlo), Excel generation and parsing, notifications, quotas
├── models/, schemas/, middleware/, tasks/
frontend/            # Next.js app (app/, components/, lib/)
docs/, claudedocs/   # design and implementation notes
```

## License

[MIT](LICENSE).
