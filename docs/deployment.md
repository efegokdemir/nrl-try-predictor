# Deploying to Render

The Render Blueprint in [`render.yaml`](../render.yaml) defines two services:

- **Backend**: a Docker web service built from `backend/Dockerfile`.
- **Frontend**: a static site built from `frontend/` and served from Render's CDN.

Use the repository's Blueprint when setting up Render so both services and their build filters are created together.

## Configure the services

Set these values on the backend service:

| Variable | Required | Notes |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string for the application's database. Keep it in Render's environment settings; do not commit credentials. |
| `ENABLE_SYNC_LOOPS` | Yes in production | Set to `true` so the backend runs its scheduled scrape and prediction sync loops. The application defaults this to `false` to protect local development databases. |
| `ODDS_API_KEY` | No | Enables bookmaker odds. The app can run without it, but odds-dependent value picks will be unavailable. |

The Blueprint sets `ENABLE_SYNC_LOOPS=true` and prompts for the database URL and odds key. The backend defaults `DB_SSLMODE` to `require` when the database URL does not specify an SSL mode.

The frontend's `VITE_API_BASE` must point to the backend's public API base URL. The Blueprint currently sets it to:

```text
https://nrl-try-predictor-backend.onrender.com/api
```

Frontend variables are included in the static build, so update `VITE_API_BASE` and redeploy the frontend if the backend URL changes. Never put database credentials or other secrets in frontend variables.

## Deploy and check the app

After connecting the repository to Render through its Blueprint flow, wait for both services to finish their first deploy. Open the static site and confirm that match data loads. Check the backend directly at `/api/health` if the frontend reports an API error.

Free Render web services spin down after 15 minutes without inbound traffic and can take about a minute to start again. This can make the first backend request after a quiet period noticeably slower; the static frontend does not wake the backend by itself. An external uptime check, if used, should call the **backend** `/api/health` endpoint and allow up to 60 seconds for a cold start. See [Render's free instance limits](https://render.com/docs/free) for the current service behaviour.

## Troubleshooting

- **The frontend loads but API requests fail:** check that the deployed frontend's `VITE_API_BASE` points to the backend URL with the `/api` suffix, then rebuild the static site.
- **The first API request is slow:** allow for a free-service cold start and check the backend `/api/health` endpoint directly.
- **The backend cannot connect to PostgreSQL:** check the Render backend's `DATABASE_URL` and confirm that its database accepts connections from the service.
- **Scheduled data is not updating:** confirm that the backend has `ENABLE_SYNC_LOOPS=true`. Local development intentionally leaves the loops disabled.

For local setup, database safety and development commands, see [Development](development.md).
