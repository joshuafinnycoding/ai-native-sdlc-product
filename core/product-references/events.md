# StreamHub Analytics Event Catalog

> **Template note:** The original listed every event key tracked in production, ordered by volume. Replace with your own catalog. This document is a reference when instrumenting new features (reuse existing events where possible) and when investigating metric anomalies. A few common examples are pre-filled — extend with your own.

Event keys ordered by volume (descending).

| SRNO | Event Key | Description |
|------|-----------|-------------|
| 1 | media_access | Detailed playback session metrics |
| 2 | app_navigation | Fired on every screen transition |
| 3 | media_click | User tapped a content card |
| 4 | media_started | Content playback initiated |
| 5 | login_funnel | Tracks each step of the login funnel |
| 6 | tab_click | User switched tab |
| 7 | impression_shown | Content card entered the viewport |
| 8 | api_failure | Backend API call failed |
| 9 | app_foreground | App returned to foreground |
| 10 | app_background | App moved to background |
| ... | `[FILL: add your remaining events]` | `[FILL]` |

---

## Conventions

`[FILL: your event naming convention, required properties on every event, PII rules — e.g. "no event may carry raw user identifiers; use hashed IDs only".]`
