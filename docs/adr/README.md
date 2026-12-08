# Architecture decision records

These records explain significant technical choices and their trade-offs. Read the linked decision before changing the behaviour it describes; check later records for superseding decisions.

- [ADR-0001: Collapse the prediction model to a single version](0001-single-model-version.md) — historical decision. ADR-0006 supersedes its comparison rationale and restores parallel model evaluation; the concerns about keeping version-specific logic isolated still apply.
- [ADR-0002: Use a timeout wrapper for frontend fetches](0002-frontend-fetch-timeout.md) — why API requests go through the shared `fetchJson()` helper.
- [ADR-0003: Keep database initialisation non-fatal at startup](0003-nonfatal-db-init-at-startup.md) — why the service can become healthy while database initialisation retries.
- [ADR-0004: Reuse one NRL API client without redirects](0004-nrl-sso-cookie-persistent-client.md) — the client behaviour required by the upstream NRL SSO flow.
- [ADR-0005: Run ongoing scrape sync in-process](0005-in-process-scrape-sync.md) — why periodic data sync is owned by the backend rather than a scheduled GitHub Actions workflow.
- [ADR-0006: Run model versions in parallel](0006-parallel-model-versions.md) — the comparison approach for the 2027 model work, including separation between versions.
- [ADR-0007: Retain full history but model on a rolling window](0007-full-history-retention-rolling-model-window.md) — why data retention and the model's estimation window have different scopes.

For the current factors used by the model, see [Model factors](../model-factors.md). The [2026 model review](../model-review-2026.md) records the evaluation metrics and guardrails for model changes.
