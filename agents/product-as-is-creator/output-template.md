# Output Template — Product As-Is Document

This is the exact structure the final `.md` file must follow. The document has two substantive parts: a feature inventory and user journeys. Nothing else.

> **Note on examples:** The feature names, endpoints, and participants below are generic placeholders used only to illustrate the format. When you generate a real document, replace them with your own product's features, endpoints, and surfaces.

---

## Document Header

```markdown
# <Product Name> — Product As-Is Document

### Source of Truth — Reverse-Engineered from Codebase

**Version:** 1.0
**Date:** <generation date>
**Platform:** <detected platform — e.g., Web, iOS, Android, Backend, Full-Stack>
**Branch:** `<branch-name>`
**App Version:** <version from manifest, if available>

---
```

## Table of Contents Structure

```markdown
## Table of Contents

### Part I: Product Context
1. [Product Overview](#1-product-overview)

### Part II: Feature Inventory
2. [Feature List](#2-feature-list)

### Part III: User Journeys
3. [User Journeys](#3-user-journeys)
4. [Feature–Journey Coverage Matrix](#4-featurejourney-coverage-matrix)
```

---

## Section Templates

### 1. Product Overview

A 2-4 paragraph prose description of what this product is and what it does, written entirely from the user's perspective. Derived from code evidence (app name, manifest, visible features, content types) but expressed as a product description — not a technical brief.

Include:
- What the product is (one sentence)
- Who uses it (inferred from features: guest users, subscribers, admins, etc.)
- Core capabilities in natural language (not a feature list — that comes in Section 2)
- Platform and form factors supported

Then a brief **Technical Context** block — just enough for someone to know what they're looking at. This is the only place technical details appear outside of Mermaid arrows.

```markdown
### Technical Context

| Attribute | Value |
|-----------|-------|
| Platform | <e.g., iOS (iPhone + iPad)> |
| Framework | <e.g., Next.js 13, SwiftUI + UIKit> |
| Architecture | <e.g., MVVM, File-based routing> |
| Min OS / Browser | <e.g., iOS 15.0+, Modern browsers> |
| App Version | <version> |
| Branch | `<branch>` |
```

This table exists to orient readers. It is not an exhaustive tech stack inventory.

---

### 2. Feature List

Organized by functional domain. Each domain is a heading with a feature table.

```markdown
## 2. Feature List

> **<N> domains · <M> features**

### 2.1 <Domain Name>

| # | Feature | Description |
|---|---------|-------------|
| F01 | **<Feature Name>** | <What the user can do. 1-2 sentences, user perspective.> |
| F02 | **<Feature Name>** | <description> |
```

**Formatting rules:**

- Bold the feature name
- Use `F##` numbering, sequential across all domains (F01, F02... F47, F48...)
- Descriptions must be user-facing language. Test: "Would a product manager who has never seen the code understand this?"
- No file paths, no class names, no code references in any column
- Each domain gets a `### 2.N` heading

**Writing feature descriptions — examples:**

Good (user-facing language):
| # | Feature | Description |
|---|---------|-------------|
| F01 | **<Primary Capability>** | Users can perform the core action the product exists for, described in plain language. |
| F02 | **<Secondary Capability>** | Users can do a related task, described from their perspective. |
| F03 | **<Background Capability>** | Users benefit from something that happens automatically, described by its outcome. |

Bad (code/implementation language — never do this):
| # | Feature | Description |
|---|---------|-------------|
| F01 | **<Primary Capability>** | `PrimaryHandler` processes requests via `CoreService` and the `acme-sdk` client. |
| F02 | **<Secondary Capability>** | Background job runs through a queue worker with retry middleware. |
| F03 | **<Background Capability>** | `BackgroundController` manages lifecycle with `StateViewModel` delegation. |

---

### 3. User Journeys

Every feature from Section 2 must be covered by at least one journey here. Journeys are Mermaid sequence diagrams preceded by a brief prose description.

```markdown
## 3. User Journeys

### UJ-01. <Journey Name>

**Covers:** F01, F05, F12

<1-2 sentence prose description of what this journey covers and when it happens.>

```mermaid
sequenceDiagram
    actor User
    participant ScreenA as Landing Screen
    participant API as Backend API
    participant ScreenB as Detail Screen

    User->>ScreenA: Open app
    ScreenA->>API: POST /session
    API-->>ScreenA: Session config + content
    ScreenA-->>User: Display content

    User->>ScreenA: Tap item
    ScreenA->>API: GET /resource/{id}
    API-->>ScreenA: Resource details
    ScreenA->>ScreenB: Open detail
    ScreenB-->>User: Resource shown

    alt Load error
        ScreenB-->>User: Show retry prompt
    end
```

---
```

**Structure per journey:**

1. `### UJ-##.` heading with descriptive name
2. `**Covers:** F##, F##, F##` — lists every feature ID this journey covers
3. 1-2 sentence prose context
4. Mermaid `sequenceDiagram` block
5. Horizontal rule `---` separator

**Participant conventions:**

- `actor User` is always first — represents the human
- Participants use descriptive role names drawn from your product (e.g. the screen's user-facing name, the service's capability name)
- Never use code class names as participants: no `MainViewModel`, `DetailFragment`, `LoginBottomSheet`
- External APIs use role labels: `Backend API`, `Auth API`, `Payment API`, `Search API`

**Arrow conventions:**

- User actions describe gestures: "Tap", "Swipe", "Type", "Scroll", "Long press"
- API calls in arrows include the endpoint name: `GET /resource/{id}` — this is the one allowed technical detail
- Responses describe what happens, not the data shape: "Resource details" not `{id: string, status: int}`
- UI feedback describes what the user sees: "Display content", "Show error toast", "Navigate to detail"

**Branching conventions:**

```mermaid
sequenceDiagram
    alt Logged-in user
        App-->>User: Show personalized state
    else Guest user
        App-->>User: Show generic state with login prompt
    end
```

- Use `alt`/`else` for branching — not `opt`
- Label branches from the user's perspective: "Logged-in user" / "Guest user", not "authToken != null"
- Always include at least one alternate path (error, auth gate, empty state)

**Notes — use sparingly:**

```mermaid
sequenceDiagram
    Note over App,API: Session must be established<br/>before any data loads
```

- Notes provide context about preconditions or constraints
- Do not use notes for code-level details (analytics events, cache writes, state management)
- Use `<br/>` for line breaks

**Diagram length:**

- Target: 20-40 lines per diagram
- Maximum: 50 lines — split into sub-journeys if longer
- Reference split journeys with: `Note over App,API: See UJ-03 for auth flow`

---

### 4. Feature–Journey Coverage Matrix

A table proving every feature is covered by at least one journey.

```markdown
## 4. Feature–Journey Coverage Matrix

| Feature | Journey |
|---------|---------|
| F01 — <Feature Name> | UJ-01 (<Journey Name>) |
| F02 — <Feature Name> | UJ-04 (<Journey Name>) |
| F03 — <Feature Name> | UJ-05 (<Journey Name>) |
| F04 — <Feature Name> | UJ-06 (<Journey Name>) |
| ... | ... |
```

Every `F##` from Section 2 must appear in this table. If a feature has no corresponding journey, it was missed — go back and create one before delivering.

---

## Footer

```markdown
---

**Document Status:** Draft — Reverse-engineered from codebase

**Source of Truth:** Codebase at branch `<branch-name>`

**Generation Date:** <date>

**Next Review Date:** [TBD]
```
