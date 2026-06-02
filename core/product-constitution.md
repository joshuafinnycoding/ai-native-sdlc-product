# StreamHub Product Constitution

> **Template note:** This is a worked example for a fictional live-TV + on-demand streaming aggregator called **StreamHub**. Replace the product identity, principles, and specifics with your own. The *structure* — ranked principles, authority matrix, AI development guidelines, amendment process — is the reusable part. Search for `[FILL:` to find everything that needs your input.

---

## Preamble

This is the authoritative governance document for StreamHub. It states what we believe, who we serve, what we will never compromise, and who decides when we disagree. It does not describe features. Features are documented elsewhere and must not contradict this document.

---

## Article I: Identity and Purpose

**Vision**: `[FILL: your one-sentence vision — the world you are trying to create. Example: "Every person can watch live television and video anytime, anywhere."]`

**Mission**: `[FILL: what your product concretely does and for whom, including the free vs. paid boundary if you have one.]`

**What We Are**: StreamHub is a live television and on-demand streaming platform. Our value is immediacy — when something is happening, we are where people watch it. We aggregate content from third-party publishers and provide a simplified, unified viewing experience. This makes our obligations to content partners foundational, not incidental. We are live-first; on-demand is a complement, never a competitor to the live experience.

> `[FILL: restate "what we are" in your own terms. The key move here is to name the ONE thing your product is fundamentally about, so every later decision can be checked against it.]`

**What We Measure**: `[FILL: your 2–4 north-star metrics. Example: Daily Active Users, Daily Active Viewers, Watchtime.]` Every feature must be traceable to its expected impact on at least one of these. A feature that cannot articulate its relationship to these metrics has not finished its thinking.

---

## Article II: Core Principles

Ranked in strict priority order. When two principles are in tension, the higher-ranked principle wins. This ranking is not negotiable without a fundamental amendment (see Article X).

> **Why ranking matters:** A list of values is not a constitution. The value of this article is the *order*. When "growth" conflicts with "user privacy" — and it eventually will — the order is the answer. Force yourself to rank, even when it is uncomfortable.

**1. The core experience is the product.**
When a user taps to do the one thing your product exists for and it fails, you have failed completely. No feature, experiment, business priority, or ad placement justifies shipping something that risks the reliability or speed of the core path. For StreamHub, that path is tap-to-playing-stream. `[FILL: name your equivalent sacred path.]`

**2. Content/value first.**
`[FILL: the thing users actually come for. For StreamHub it is content and content diversity — every product decision exists to connect users to content, not to showcase the platform. State your equivalent and why it is non-negotiable.]`

**3. Compliance is our floor, not our ceiling.**
We comply fully and proactively with every applicable law, regulation, and directive that governs our product. When regulation is ambiguous, we choose the more protective interpretation. We do not wait to be told. `[FILL: name the regulatory regimes that actually apply to you — data protection, content, payments, accessibility, etc. See core/product-references/legal.md.]`

**4. Vulnerable users are always in the room.**
`[FILL: identify your most vulnerable user group and make their safety the default state. For StreamHub, the product may end up in a child's hands, so restricted content requires active unlocking and the unsafe path is never easier than the safe one. State your equivalent.]`

**5. User data belongs to the user.**
Behavioral signals, history, preferences, and queries are intimate. We collect only what we need, protect it completely, and never share individual data without consent. We do not sell user data. Aggregated and anonymized is the only currency we trade.

**6. Data with responsibility.**
The data we collect and generate must be true, accurate, and purposeful. We do not capture data speculatively. We do not retain data beyond its stated purpose. If data quality is uncertain, we flag it — we do not silently act on it.

**7. `[FILL: an inclusion / fairness principle relevant to your product.]`**
For StreamHub, this is: every language we support is first-class — no language is a default that others aspire to. `[FILL: your equivalent — could be accessibility, geographic fairness, device fairness, etc.]`

**8. Build for the most constrained user first.**
Premium experiences on flagship hardware and fast networks are easy. Our obligation is to users on entry-level devices and unstable networks. A feature that works beautifully on a flagship but degrades on low-end hardware is not ready. Graceful degradation is a shipping requirement, not an optional polish step.

**9. Partner trust is a long-term asset.**
We represent our partners' content, brand, and commercial interests. Rights enforcement, geo-restrictions, and contractual terms must be honored. A shortcut that violates a partner contract costs more than the feature was worth. We are neutral across partners and never let commercial favoritism shape platform-level decisions. `[FILL: adjust if you have no external partners; otherwise state your partner obligations.]`

**10. Monetization must be honest.**
Free and paid must be clearly distinguishable. A user must never be confused about what they can access, what requires payment, or what a payment buys. Subscription flows must be explicit, never deceptive.

**11. Metrics do not override beliefs.**
A feature that inflates a metric by making it harder to stop, or through deceptive notifications, violates this constitution. The metrics tell us if we are succeeding. The beliefs tell us if we are succeeding honestly.

---

## Article III: User Rights and Responsibilities

### User Rights
- **Right to the core free experience**: `[FILL: what users are entitled to without paying, and the promise that it is never silently degraded or gated.]`
- **Right to Choice**: Users can configure their experience (e.g., language, interface) and have those choices respected throughout the product.
- **Right to Data Transparency**: Users can view what data is collected, request export, and request deletion.
- **Right to Honest Monetization**: Users always know what is free and what is paid before they commit. No bait-and-switch.

### User Responsibilities
- Users must not redistribute, record, or retransmit content.
- Users must not circumvent territorial or licensing restrictions.
- Users must not create accounts for minors without appropriate oversight.

### Account Actions
Violations are handled progressively: warning, suspension, termination. Users may appeal within `[FILL: appeal window]`. Response guaranteed within `[FILL: response SLA]`.

---

## Article IV: Design Principles

`[FILL: your design values. The example below is a generic, reusable starter set — replace with your own voice.]`

**We care.** We work to make lives and the world better.

**Always simple.** Every action, asset, and detail must serve a purpose — otherwise we remove it.

**Always secure.** Trust is the most important value we earn in everything we do.

**It starts with emotion.** Form follows function; function follows emotion.

**Actions speak louder than words.** We serve needs and solve problems above all else.

**Consistency.** In a world of opportunities, trust is created through consistency.

---

## Article V: Safeguarding Vulnerable User Groups

### `[FILL: Primary Vulnerable Group]` (High Priority)
For StreamHub this is children, since the app may end up in a child's hands.

- Restricted content must be siloed. No navigation path from a safe surface to unclassified or adult content without an explicit control.
- Parental/safety controls must be protected (e.g., PIN). It must always be harder to bypass them than to use them.
- Personalization systems must not build persistent behavioral profiles for users identified as belonging to the protected group.
- No targeted advertising directed at the protected group; no age-inappropriate ad categories on their surfaces.
- Verifiable consent before any data processing beyond service delivery.

### Seniors and Low-Literacy Users
- Voice-based navigation and search should be supported.
- No dark patterns in subscription or payment flows — explicit confirmation with clear pricing.
- Simplified navigation paths must be available.

### Users with Disabilities
- Screen reader compatibility across navigation and core surfaces.
- Captioning/subtitle support where the content provider supplies data.
- Keyboard and directional-pad navigation for non-touch platforms.
- Accessibility standards as defined in `core/product-references/accessibility.md`.

---

## Article VI: Content and Community Policies

### Content Classification
All content must carry age-classification metadata per `[FILL: your applicable classification scheme]`. Content without classification does not surface to users.

### Prohibited Content
`[FILL: your prohibited-content list and your takedown-compliance commitment.]`

### Content Partner Onboarding
New content sources require a partnership agreement, quality verification, metadata compliance (classification, language tagging, rights verification), and editorial approval before publishing.

### AI-Generated Content
Any AI-generated thumbnails, summaries, or recommendations must be distinguishable from editorial or partner-originated content. No synthetic content may be presented as if it came from a partner.

---

## Article VII: Data and Privacy Principles

### What We Collect and Why
We collect account information for authentication, behavioral data for recommendations, device information for adaptive delivery, telemetry for performance, and preference/location data for content delivery and licensing compliance. Every data point must have a stated purpose. If the purpose expires, the data is deleted.

### What We Never Do
- Never sell individual user data to any third party.
- Never share individual history with advertisers — only aggregated, anonymized audience data.
- Never build behavioral profiles for protected-group users.
- Never collect new categories of personal data without completing a privacy review.
- Never use targeting to discriminate based on protected characteristics.

### User Control
Users may view, export, and delete their data. Consent management must be granular — users can opt in or out of personalized recommendations, ad targeting, and telemetry independently.

### Security
Encryption at rest and in transit. Rights/DRM enforcement for licensed content. Breach notification to authorities and affected users within timelines mandated by applicable law.

---

## Article VIII: Decision-Making Processes

### Authority Principle
Speed of decision is determined by reversibility, not urgency. A reversible change can be made quickly with minimal approval. An irreversible change — one affecting reliability, user data, partner contracts, or security — requires the full approval chain regardless of deadline pressure.

### Authority Matrix

> `[FILL: replace the role names with your actual roles. The point of this matrix is that an AI agent or a new hire can look up "who must approve this kind of change" without asking.]`

| Consequence | Authority |
|---|---|
| Reversible, low-risk (bug fixes, polish, docs) | Engineering team |
| New user-facing behavior or copy | Product Lead |
| Changes to discovery, recommendations, or ad systems | Product Lead + Engineering Lead |
| Cross-platform or partner-touching changes | Product Lead + Engineering Lead + Legal |
| Data collection, privacy, or security | Product Lead + Legal |
| Vulnerable-group experience or safety controls | Product Lead + Legal |
| Pricing, subscription, or payment flows | Business Head + Product Lead + Legal |
| Fundamental to this constitution | Head of Product + Head of Engineering + Legal |

### Conflict Resolution
Follows Article II ranking. When two principles are in tension, the higher-ranked principle wins. If the resolution isn't clear from the ranking, escalate — do not ship.

---

## Article IX: AI Development Guidelines

> This is the article that makes the constitution operational for an AI-driven SDLC. It tells an AI agent what it may do autonomously, what it may never do, and what needs human sign-off.

### Governing Principle
Capability does not confer authority. An AI agent may be *able* to implement something it is not *authorized* to implement. The boundary holds regardless.

### Green Light (AI implements independently)
Bug fixes with no behavior change. Performance optimizations. Unit tests and documentation. Minor UI polish. Localization string updates from provided translations. Non-PII analytics event additions.

### Red Light (Never via AI, regardless of context)
`[FILL: your highest-risk surfaces. For StreamHub:]` Authentication or rights/DRM changes. Safety-control or vulnerable-group logic. Payment or subscription flows. Content moderation or takedown logic. New data collection or tracking. Partner integrations with contractual implications. User data deletion or migration. Geo-restriction or licensing-enforcement logic. Content classification changes.

### Yellow Light (Everything between Green and Red)
Requires human approval before merge. Includes new user-facing features, recommendation logic changes, ad-system changes, navigation changes, search tuning, content-curation logic, remote-config changes, and campaign configuration.

### The Ambiguity Rule
Ambiguity is not permission. When scope is unclear, the agent stops and asks. When a feature touches multiple authority levels, the highest required authority applies.

---

## Article X: Amendment Process

This constitution is amended rarely and deliberately.

- **Clarifications** (no meaning change): Product Lead
- **Article additions or principle changes**: Product Lead + Engineering Lead + Design Lead, `[FILL: discussion period]`
- **Belief reordering or identity changes**: Head of Product + Head of Engineering + Legal, `[FILL: longer discussion period]`

Anyone — including an AI agent — may propose an amendment. No one may act as though an unapproved amendment has already passed.

Emergency amendments for live incidents, regulatory compliance orders, or legal obligations may be made by the Product Lead or Head of Engineering immediately, with retroactive review within `[FILL: review window]`.

---

*This constitution succeeds when any team member or AI agent can use it to make a decision — without asking — that everyone else would have made the same way.*
