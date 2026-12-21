# OracleDeck

OracleDeck is a forecasting prototype with a Python bot, an Express/Prisma API, a Next.js dashboard, and shared Zod schemas. It is intended to research Metaculus questions, publish forecasts, store forecast batches in PostgreSQL, and display forecast and resolution analytics.

The checked-in project is not verified as production-ready. Some deployment and integration descriptions do not match the current source; those gaps are listed below.

## Components and data flow

- `bot/`: a Python 3.11 forecasting bot built on `forecasting-tools`. It researches questions with several routed models, handles binary, multiple-choice, and numeric questions, and publishes reports to Metaculus. Its entry point currently targets the configured Spring tournament, Market Pulse, and the current MiniBench.
- `apps/api/`: the API referenced by the DigitalOcean deployment specs. It validates forecast batches with Zod, stores them through Prisma, exposes forecast and analytics routes, and can synchronize resolutions from Metaculus when its authenticated sync route is called.
- `frontend/`: a Next.js dashboard that reads the API and uses SWR plus server-side revalidation to display forecasts, calibration, Brier score, and extremization analytics.
- `apps/api/src/shared/`: the schema used by the deployed API variant.

The intended flow is bot research and forecasting, forecast ingestion into PostgreSQL, resolution sync, then dashboard analytics. However, the current bot entry point publishes to Metaculus and does not call the API ingest route, so the end-to-end bot-to-database flow is not currently wired.

## Repository layout warning

The repository contains duplicate API and shared-package layouts:

- DigitalOcean specs in `.do/app.yaml` and `.digitalocean/app.yaml` deploy `apps/api`.
- `backend/` and `shared/` contain a separate API/shared variant.
- `packages/shared/` contains another copy of the shared schema.

The local commands below target `apps/api`, because that is the variant selected by the deployment specs. The duplicate trees should not be assumed to stay synchronized.

## Run the API locally

Requirements: Node.js, PostgreSQL, and a Metaculus token. From the repository root:

```bash
cd apps/api
npm ci
export DATABASE_URL=postgresql://postgres:postgres@localhost:5432/oracledeck
export METACULUS_TOKEN=replace_me
npx prisma db push
npm run dev
```

`npx prisma db push` is intended for a disposable local database. Use controlled migrations for any shared or deployed database. The server listens on port `8080` by default and exposes `/health` and `/healthz`.

`METACULUS_API_BASE` overrides the Metaculus API base URL. `VERCEL_DEPLOY_HOOK_URL` is optional; when set, accepted forecast batches trigger that deploy hook.

## Run the dashboard locally

Start the API first, then run:

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

`.env.example` sets `NEXT_PUBLIC_BACKEND_URL=http://localhost:8080`. Change it when the API is hosted elsewhere.

## Run the forecasting bot

From the repository root:

```bash
cd bot
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m oracledeck_bot.main --help
```

A real run requires the relevant Metaculus and model/router credentials. The GitHub workflow supplies `METACULUS_TOKEN`, AgentRouter credentials through the Anthropic- and OpenAI-compatible variables, `TINYFISH_API_KEY`, `EXA_API_KEY`, and related API URLs.

> **External-side-effect warning:** `PYTHONPATH=src python -m oracledeck_bot.main` is a live run. It can incur API usage and publish real forecasts and reports to Metaculus. The workflow `.github/workflows/forecasting-bot.yml` is scheduled every 30 minutes and also supports manual dispatch. Do not run it unless those effects are intended.

Although the workflow defines `BACKEND_URL`, the current `bot/src/oracledeck_bot/main.py` contains no backend ingest call. Setting that variable alone does not synchronize bot output to the API.

## Automation and known gaps

- The forecasting workflow runs every 30 minutes and can publish real forecasts.
- Both DigitalOcean specs set `deploy_on_push: true` for `apps/api` on `main`.
- Those specs declare a nightly `sync-resolutions` job targeting `dist/scripts/sync-resolutions.js`, but no corresponding source file exists under `apps/api/src`. The checked-in tree therefore does not provide the declared job entry point.
- The API has an authenticated `POST /api/resolutions/sync` route, but calling it is separate from the missing scheduled-job entry point.
- No application test suite or CI test workflow is present. This README update is documentation-only; no live bot, database migration, deployment, or external API was run or validated.
