# NRL Try Predictor

A prediction site for who's going to score tries in NRL (rugby league) matches. It combines
historical match data with live team lists to produce a try-scoring probability for every
player named to play, plus a win probability for each team.

FastAPI backend + React/Vite frontend, backed by a Postgres (Supabase) database of historical
match data scraped from the public NRL website API.

## Features

- Try-scoring probability for every player in a named team list, ranked or grouped by position
- Win probability and predicted scoreline for each match
- "Best Edge" — picks where the model's probability beats the best bookmaker price
- Head-to-head history — try scorers from the last two meetings between the two teams
- Accuracy tracking — how the model's predictions have actually performed over time
- Team and player stat pages, searchable across the full scraped history

## Tech stack

- **Backend**: Python / FastAPI, Postgres (Supabase), `httpx` for the live NRL API client
- **Frontend**: React + Vite
- **Deployment**: Render (`render.yaml`), local dev via Docker Compose

## Getting started

### Backend (from `backend/`)

```
pip install -r requirements.txt
uvicorn main:app --reload --port 8000        # dev server
python scrape_job.py                         # one-shot: full historical scrape if DB empty, else incremental sync

pip install -r requirements-dev.txt          # adds pytest
pytest                                       # test suite (no database or network needed)
```

### Frontend (from `frontend/`)

```
npm install
npm run dev        # Vite dev server; proxies /api -> $VITE_PROXY_TARGET (default http://localhost:8000)
```

### Full stack with Docker Compose (from repo root)

```
docker compose up --build
```

The backend is available on `:8000` and the frontend on `:3000`. Docker Compose starts a
local PostgreSQL service (`db`) and sets `DATABASE_URL` for the backend automatically.
`ODDS_API_KEY` is optional; bookmaker odds are unavailable when it is unset.

### Populate the local database

The Compose database starts empty, and the local override disables the periodic sync loops. To load the historical dataset (and sync the current season on later runs), execute the scraper inside the backend container:

```sh
docker compose exec backend python scrape_job.py
```

On an empty database this runs the full historical scrape; when matches already exist it syncs the current season. The scraper calls the public NRL API and writes to `DATABASE_URL`. Compose defaults that URL to its local `db` service. Before running the command, check that `DATABASE_URL` has not been overridden to point at a remote or production database.

### Local database safety

`docker compose up --build` also loads `docker-compose.override.yml`, which starts the
development servers and defaults `ENABLE_SYNC_LOOPS=false`. This disables the periodic
scrape and prediction sync loops, **not all database writes**: startup initialization and
application requests can still modify data. Keep local development pointed at the
Compose-managed `db` service rather than a production database.

Compose sets `DB_SSLMODE=disable` for its local PostgreSQL container. When running the
backend directly against a remote PostgreSQL database, configure `DATABASE_URL` and use
a suitable TLS setting (typically `DB_SSLMODE=require`).

## Project structure

```
backend/    FastAPI app, NRL scraper, prediction model, Postgres access
frontend/   React/Vite single-page app
docs/       Architecture decision records and other reference docs
```

## Documentation

- [`AGENTS.md`](AGENTS.md) — architecture, data flow, caching layers, and other details for
  anyone (human or AI agent) working on this codebase
- [`docs/adr/`](docs/adr) — architecture decision records explaining *why* certain non-obvious
  choices were made
- [`docs/model-factors.md`](docs/model-factors.md) — the full list of factors the prediction
  model weighs

## Disclaimer

This site is for informational and entertainment purposes only. Predictions are statistical
estimates, not betting advice. Please gamble responsibly.
