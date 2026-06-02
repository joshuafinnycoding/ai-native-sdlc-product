# Product Spec — FEATURE-0001 (Continue Watching)

**Status:** Approved
**Version:** 1.0

## 1. Summary
A home rail that surfaces a logged-in user's in-progress on-demand titles, resumable at the saved position, synced cross-device.

## 2. Constitutional Alignment Check
- **#1 Core experience is the product:** Rail is fetched async and must never block or delay home render or playback. ✅
- **#4 Vulnerable users:** No new behavioral profiling; uses existing resume data only; not shown for protected-group profiles. ✅ (Yellow-light — personalization surface — approved by Product Lead.)
- **#6 Data with responsibility:** If a resume position is missing or stale beyond [FILL] days, the title is omitted rather than shown with a wrong position. ✅
- No Red-light items triggered.

## 3. Proposed Solution
On Home load, the client requests the user's in-progress list from the watch-history service, filters to on-demand titles with valid resume positions, and renders the rail near the top. Tapping a card launches playback at the saved offset.

## 4. Functional Requirements
1. Fetch in-progress titles for the authenticated user.
2. Show at most [FILL] titles, most-recently-watched first.
3. Each card displays thumbnail, title, and percent-watched.
4. Tapping resumes playback at the saved offset.
5. Completed or expired titles are excluded.

## 5. Acceptance Criteria (Given / When / Then)
(See business-requirements.md; mirrored here for engineering.)

## 6. Non-Functional Requirements
- Rail data fetch P95 ≤ [FILL] ms; failure must degrade silently (hide rail).
- No increase to Home time-to-interactive.
- Resume offset accurate to within [FILL] seconds.

## 7. Impacted Systems / APIs
- Watch-history service: in-progress list endpoint (see `openapi/example_service/`).
- Home service: rail injection.
- Playback: resume-at-offset support (existing).

## 8. Edge Cases & Failure Modes
- Watch-history unavailable → hide rail, no error UI.
- Title removed from catalog → exclude.
- Position past credits threshold → treat as completed, exclude.

## 9. Success Metrics
Resume rate, watchtime per session; counter-metric: Home time-to-first-playback.

## 10. Open Questions
- Should we cap rail age (e.g., drop titles untouched for [FILL] days)? Proposed: yes.
