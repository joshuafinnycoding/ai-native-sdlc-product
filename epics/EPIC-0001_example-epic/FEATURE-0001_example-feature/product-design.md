# Product Design — FEATURE-0001 (Continue Watching)

**Status:** Final
**Design files:** [FILL]

## User Flows
```mermaid
graph LR
A[User opens Home] --> B{Has in-progress titles?}
B -->|Yes| C[Continue Watching rail shown near top]
B -->|No| D[Rail hidden]
C --> E[User taps a card]
E --> F[Playback resumes at saved position]
```

## Wireframes / Mocks
[FILL: link mocks for mobile, web, TV.] Card shows thumbnail, title, and a progress bar reflecting percent watched.

## States
- **Empty:** Rail hidden entirely (no zero-state copy).
- **Loading:** Skeleton cards.
- **Error:** Rail hidden; do not show a broken rail.
- **Populated:** Up to [FILL] most-recent in-progress titles, most recent first.

## Platform Adaptations
- **TV:** D-pad focus moves card-to-card; focused card scales and shows title.
- **Mobile/Web:** Horizontal scroll.

## Accessibility Notes
Progress communicated via text label ("45% watched"), not color alone. Cards are screen-reader labeled with title and resume position.
