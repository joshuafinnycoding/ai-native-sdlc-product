# Business Requirements — FEATURE-0001 (Continue Watching)

**Status:** Final

## Business Goal
Increase on-demand completion rate and watchtime per session by removing friction in resuming titles.

## Success Metrics & Counter-Metrics
- **Primary:** On-demand resume rate; watchtime per session.
- **Counter-metric:** Time-to-first-playback on Home must not regress (principle #1).

## User Stories
- As a logged-in user, I want to see titles I haven't finished, so I can resume quickly.
- As a multi-device user, I want my position to sync, so I can continue on any screen.

## Acceptance Criteria (Given / When / Then)
- **Given** a user has an in-progress title, **when** they open Home, **then** a Continue Watching rail appears within [FILL: ms] showing that title with an accurate progress indicator.
- **Given** a user finishes a title, **when** Home next loads, **then** that title is removed from the rail.
- **Given** a user has no in-progress titles, **when** they open Home, **then** the rail is not shown.

## Out of Scope
Live catch-up resume (deferred to a later feature).

## Go-To-Market
Silent rollout behind a remote-config flag; ramp [FILL]% → 100% with metric monitoring.
