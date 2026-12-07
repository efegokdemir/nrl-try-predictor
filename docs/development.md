# Local development

The quickest way to run the whole application is Docker Compose from the repository root:

```sh
docker compose up --build
```

The frontend is available at `http://localhost:3000` and the backend at `http://localhost:8000`. Compose starts a local PostgreSQL service and connects the backend to it. The database container is deliberately not published to a host port.

Compose automatically loads `docker-compose.override.yml`. The override enables Vite and Uvicorn hot reload and sets `ENABLE_SYNC_LOOPS=false`, so the periodic scraper and prediction sync loops do not run during local development. Normal application startup and requests can still write to the configured database, so keep local development pointed at the Compose database rather than production.

## Run services on the host

For the backend, use Python 3.11 and a PostgreSQL database reachable from your machine:

```sh
cd backend
python -m pip install -r requirements.txt -r requirements-dev.txt
uvicorn main:app --reload --port 8000
```

For the frontend, use Node.js 20:

```sh
cd frontend
npm install
npm run dev
```

The Vite dev server proxies `/api` to `http://localhost:8000` by default. Set `VITE_PROXY_TARGET` if the backend listens somewhere else. A host-run backend cannot use Compose's `db` hostname: that name only resolves inside the Compose network, and the database port is not exposed to the host.

## Configuration

| Variable | Local default | Notes |
|---|---|---|
| `DATABASE_URL` | Compose PostgreSQL URL using host `db` | Set a host-reachable PostgreSQL URL when running the backend outside Compose. |
| `DB_SSLMODE` | `disable` in Compose; otherwise `require` | Compose's local database has no TLS certificates. An explicit `sslmode` in the connection string takes precedence. |
| `ENABLE_SYNC_LOOPS` | `false` | Keeps the periodic scrape and prediction sync loops off locally. It does not make all application paths read-only. |
| `ODDS_API_KEY` | Unset | Optional; odds-dependent features are unavailable without it. |
| `VITE_PROXY_TARGET` | `http://localhost:8000` | Vite's API proxy target. Compose sets this to `http://backend:8000`. |

Keep database credentials and API keys out of source control. Use a local or disposable database for development; disabling the sync loops alone does not prevent all writes.

## Checks

From `backend/`, install `requirements-dev.txt` and run:

```sh
pytest
```

The backend test suite is designed to run without a database or network connection.

From `frontend/`, build the static frontend with:

```sh
npm run build
```

For the Render service layout and production environment variables, see [Deploying to Render](deployment.md).
