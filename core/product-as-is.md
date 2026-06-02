# StreamHub — Product As-Is

> **Template note:** This is the **living document** — the current production reality, ideally reverse-engineered from the codebase (the `product-as-is-creator` agent in `agents/` automates this). Where `product-overview.md` describes how the product is *meant* to work, this describes how it *actually* works today. It must be updated alongside every production deployment. Replace the example content; keep the structure.

**Last reverse-engineered:** `[FILL: date]`
**Source of truth:** `[FILL: which repos/services were scanned]`

---

## How to read this document

Each section maps to a screen, route, or capability that exists in production today. Entries describe observed behavior, not intended behavior. If something here looks wrong, it is either a bug to file or a gap between intent (`product-overview.md`) and reality.

---

## 1. App Shell & Navigation

`[FILL: the actual top-level navigation as it exists in the shipped app — tabs, routes, entry points. List what is really there, including any legacy surfaces.]`

## 2. Authentication (As Built)

`[FILL: the real auth implementation — endpoints, token types, session handling, device limits, edge cases that exist in code. Keep infrastructure details generic if this will be shared: say "relational store" / "document store" rather than naming specific databases.]`

## 3. Home / Discovery (As Built)

`[FILL: the real homepage composition — how rails are fetched and ordered, what the recommendation service actually returns today, pagination behavior.]`

## 4. Playback (As Built)

`[FILL: the real playback path — stream URL resolution, entitlement checks, rights/DRM enforcement, ad insertion, fallback behavior on failure.]`

## 5. Search (As Built)

`[FILL: the real search behavior — what is indexed, language handling, ranking, known limitations.]`

## 6. Subscriptions & Payments (As Built)

`[FILL: the real subscription/payment flows in production, including any in-flight migrations.]`

## 7. User Actions (As Built)

`[FILL: watchlist, favorites, recordings, continue-watching as actually implemented.]`

## 8. Known Gaps & Tech Debt

`[FILL: a running list of where reality diverges from intent, and known fragile areas. This section is gold for AI agents — it tells them where NOT to assume things work cleanly.]`

---

> **Maintenance rule:** This document is only useful if it is true. A stale as-is document is worse than none, because it gives AI agents false confidence. Regenerate it on a regular cadence using the `product-as-is-creator` agent, and after any significant deployment.
