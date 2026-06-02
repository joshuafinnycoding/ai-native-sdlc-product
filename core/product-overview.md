# StreamHub Product Overview

> **Template note:** This is the detailed, domain-by-domain map of the product as it is intended to work. It is longer and more granular than the strategy doc. The example below shows the expected sections and the Mermaid-diagram convention for user journeys. Replace content with your own; keep the structure. Search for `[FILL:`.

---

# 1.A. User Types

`[FILL: describe your user types. The StreamHub example has Guest users (no login) and Logged-in users, the latter split into Subscribed and Unsubscribed.]`

StreamHub has two primary user types: Guest users (without login) who can browse the catalog and watch guest-free content, and Logged-in users who authenticate via `[FILL: your auth method]`. Logged-in users are further divided into Subscribed users (premium plan: on-demand + premium linear) and Unsubscribed users (free channels, catch-up, ad-supported only).

```mermaid
graph TD
A[User Opens StreamHub] --> B{Logged In?}
B -->|No| C[Guest User]
C --> C1[Browse Full Catalog]
C --> C2[Watch Guest-Free Content Only]
C --> C3[No Watchlist / Record / Favourites]
B -->|Yes| D[Logged In User]
D --> E{Has Premium Plan?}
E -->|No| F[Unsubscribed User]
F --> F1[All Free Live Channels]
F --> F2[Catch-up Window]
F --> F3[Ad-Supported On-Demand]
F --> F4[Browse Premium Catalog + Trailers]
F --> F5[Subscribe CTA on Premium Content]
E -->|Yes| G[Subscribed User]
G --> G1[All Free Channel Access]
G --> G2[Premium On-Demand]
G --> G3[Premium Linear Channels]
G --> G4[Full Player Features]
```

# 1.B. Content Types

`[FILL: your content taxonomy.]` StreamHub content divides into Linear content (live broadcast channels — free, ad-supported, and premium linear) and On-Demand content (ad-supported vs. subscription-based).

```mermaid
graph TD
A[StreamHub Content] --> B{Content Category}
B -->|Linear| C[Live Broadcast Channels]
C --> C1[Free Live Channels]
C --> C2[Ad-Supported Channels]
C --> C3[Premium Linear - Subscription Required]
B -->|On-Demand| D[Video on Demand]
D --> E{On-Demand Type}
E -->|Ad-Supported| F[Free for All Logged-in Users]
E -->|Subscription| G[Requires Premium Plan]
```

# 2. Login Flow

`[FILL: describe your authentication and session model — auth method, device limits, fallback for ineligible users.]`

```mermaid
sequenceDiagram
    participant U as User
    participant App
    participant Auth as Auth Service
    U->>App: Enter identifier
    App->>Auth: Request verification code
    Auth-->>U: Send code
    U->>App: Submit code
    App->>Auth: Verify code
    Auth-->>App: Issue session tokens
    App-->>U: Logged in
```

# 3. Content Discovery

`[FILL: home layout, rails, search, recommendations, categories. Describe how a user finds content. Use Mermaid diagrams for non-trivial flows.]`

# 4. Playback

`[FILL: the path from content selection to playing stream, including entitlement checks, DRM/rights enforcement, adaptive bitrate behavior, and ad insertion if applicable. This is the most important domain for a streaming product — be thorough.]`

# 5. Subscription & Monetization

`[FILL: plans, pricing tiers, purchase/renewal flows, payment providers, free-vs-paid boundaries. Keep payment-provider names generic unless this repo is private.]`

# 6. User Actions & Personalization

`[FILL: watchlist, favorites, recordings, continue-watching, cross-device sync, preferences.]`

# 7. Platform Variations

`[FILL: how the experience differs across platforms — mobile, web, TV, etc. Cross-reference product-platforms.md for the constraint details.]`

---

## How to maintain this document

- This is the **intended** product map. The reverse-engineered reality lives in `product-as-is.md`.
- When the two diverge, that divergence is either a bug or a planned change — make it explicit.
- Use Mermaid for every non-trivial flow so AI agents can parse the logic, not just the prose.
