# System architecture

This page gives a high-level map of the services and data flow. See the root [development instructions](../AGENTS.md) for commands and environment details, and the [domain glossary](../CONTEXT.md) for project terminology.

## Services and data flow

```mermaid
flowchart LR
    Browser[Browser] --> Web[React frontend]
    Web -->|API requests| API[FastAPI backend]
    API --> Model[Prediction model]
    API --> DB[(PostgreSQL)]
    Model --> DB
    NRL[Public NRL API] --> Client[Backend NRL client]
    NRL --> Scraper[Scraper and background sync]
    Client --> API
    Scraper --> DB
    API -->|optional bookmaker prices| Odds[The Odds API]
```

- The React application renders the site and sends API requests to FastAPI. In local development, Vite proxies requests; in the deployed frontend, `VITE_API_BASE` points at the backend.
- FastAPI loads current NRL fixtures and team lists through the NRL client, reads historical records from PostgreSQL, and calls the prediction model for estimates.
- The scraper stores historical and current-season data in PostgreSQL. The backend also runs the periodic scrape and prediction-sync tasks when `ENABLE_SYNC_LOOPS=true`.
- The optional Odds API integration supplies bookmaker prices when `ODDS_API_KEY` is configured. Without it, the app still provides model predictions but bookmaker-dependent comparisons are unavailable.

## Local and deployed environments

Render runs the backend and frontend as separate services; their build and routing configuration is in [`render.yaml`](../render.yaml). Local development uses Docker Compose and its override file to keep the writing background loops off by default.

That setting does not make the local application read-only: startup initialization and application requests can still write to the configured database. Keep local development pointed at the Compose-managed database, as described in the [README safety notes](../README.md#local-database-safety).

## Further reading

- [Model factors](model-factors.md) — inputs and adjustments used for try and win estimates.
- [Architecture decision records](adr/) — decisions behind non-obvious implementation choices.
- [Agent references](agents/README.md) — domain terminology and issue-tracker workflow.
