---
name: product-spec-writing
description: Create comprehensive Product Requirements Documents (PRDs) for new features or enhancements to existing products, following a structured template with constitutional alignment and quality standards.
---

# Product Specification Writing Skill

## Purpose
Create comprehensive, actionable Product Requirements Documents (PRDs) that engineering, design, and QA teams can immediately work from. The output should reduce ambiguity, eliminate back-and-forth during development, and serve as the single source of truth for a feature. Acceptance criteria must be written so QA can directly derive test cases from them.

## When to Use This Skill
- Writing a product spec/PRD for a new feature
- Creating specifications for feature enhancements
- Documenting product requirements
- Drafting technical product documentation
- Creating structured feature proposals

---

## Repository Structure

The skill expects documents organized in a specific repo structure. Claude should look for files in these locations:

```
core/
├── product-constitution.md      # Vision, principles, authority matrix, quality checklists
├── product-as-is.md             # Current product state for the BASE PLATFORM — user journeys, API endpoints, architecture
├── product-overview.md          # Features, user roles, capabilities
├── product-strategy.md          # Positioning, segmentation, competitive landscape
└── product-references/
    ├── accessibility-guidelines.md
    ├── legal-guidelines.md
    └── design-guidelines.md

features/{feature-folder}/
├── product-research.md          # User research, market research, competitive analysis
├── business-requirements.md     # Problem definition, business value, success metrics, functional requirements
└── product-spec.md              ← OUTPUT (this is what the skill produces)

# EXTERNAL — in each platform's dev repo (path provided by PM):
platform-constraints-{platform}.md   # Deviations from base platform (different flows, missing capabilities,
                                     # alternate interactions, performance differences, UI limitations)
```

**Note:** `product-timeline.md` may exist in `core/` but is a release history file. The skill does not need to read or reference it.

### Platform Constraints Model

`product-as-is.md` describes the current product state for the **base platform**. Non-base platforms may deviate from this baseline — different user flows, missing steps, alternate interaction patterns (e.g., D-pad vs tap), different performance targets, or missing UI elements.

These deviations are documented in **platform constraint files** (`platform-constraints-{platform}.md`), one per platform, stored in each platform's own dev repo.

**Key rules:**
- The skill must ask the PM which platforms are in scope for this feature
- For each in-scope platform, ask for the path to its platform constraint file
- If the PM does not provide platform constraints, the spec is written for the **base platform only** — this is stated explicitly in the spec
- If platform constraints are provided, deviations are woven into user journeys, acceptance criteria, UX requirements, and performance targets using platform flags

### Input Handling Rules
- **Never accept links as references** — all documents must be uploaded files
- Documents should be .md but .docx, .pdf, .txt are acceptable
- If a user provides a link, politely request they upload the document instead
- If documents are uploaded rather than in the repo, map them to the repo structure above by content

---

## Scope Boundaries — What the Spec Does and Does NOT Cover

The spec is a **product decision document**. It captures decisions that only the Product Manager can make. Other artifacts own everything else. This boundary prevents the spec from becoming redundant with design files, engineering documentation, or QA test catalogs.

| The spec OWNS | The spec does NOT cover (other artifacts own) |
|---------------|----------------------------------------------|
| Product behavior decisions — what happens when X | Visual mocks, dimensions, colors, icon positions → **Design (Figma)** |
| Numerical rules — limits, thresholds, ranges, durations | API request/response schemas → **Engineering (API docs)** |
| Exact functional copy — error messages, button labels, status text, CTA text (final approved strings) | Element IDs, automation hooks → **QA (Test catalog)** |
| State coverage — loading, access denial, lifecycle, boundary violations | Implementation details (algorithms, libraries) → **Engineering** |
| CMS-driven configurability declarations | Exhaustive test scenario enumeration (every input combination, every HTTP status code, every character class) → **QA (Decomposition matrix)** |
| Cross-spec reconciliation | Marketing/promotional copy on banners and merchandising surfaces → **Design (Copy deck)** |
| Acceptance criteria from which QA derives test cases | |

**Practical implications:**

- **Specify exact functional copy strings — final, approved.** Write: *"On payment failure, the error message reads 'Payment failed. Please try again.' with a 'Retry' button."* Not: *"On payment failure, an error message is shown."* The exact strings make the use case unambiguous and let QA verify them as written. The copy must be finalized before sign-off — Design provides the strings, the spec carries them.
- **Do not specify visual treatment beyond functional intent.** Write: *"Premium content is visually distinguished from free content."* Not: *"Premium content has a 16x16px gold crown icon at top-left with #FFD700 fill."*
- **Do not enumerate every input validation case.** Write: *"Username must be 3-20 alphanumeric characters."* Not 11 separate criteria for each character class.
- **Do not enumerate every HTTP status code response.** Write: *"On API failure, the error message reads 'Something went wrong. Please try again.' with a 'Retry' button; on session expiry, redirect to login."* Not separate criteria for 400, 401, 403, 404, 500, 503, timeout.
- **Marketing/promotional copy on banners, merchandising rails, and seasonal campaigns is not in the spec.** That copy is dynamic and Design/Marketing-owned. Functional copy (errors, status, CTAs, form labels) is in the spec.

**However, when an element is CMS-driven, the spec MUST declare it.** CMS configurability is a product decision. Format:

> "Carousel item count: CMS-driven. Default 10, min 5, max 15."
> "First-rail auto-rotation interval: CMS-driven. Default 5s, min 3s, max 10s."

This tells engineering it must be configurable, tells QA the boundaries to test, and tells design the range to accommodate — without the spec specifying implementation.

---

## Hard Gates

These four items **MUST** be present before the skill can produce a spec. If missing from both the conversation and `business-requirements.md`, Claude must ask the PM explicitly and **not proceed** until they are provided.

### 1. Problem Definition
- **Source:** PM provides directly OR inherited from `business-requirements.md`
- **What's required:** A specific, quantified (where possible) statement of the problem this feature solves — who is affected, how, and how badly
- **If missing:** Ask: *"I need the problem definition before I can write this spec. What specific problem does this feature solve, and who is affected? If this is documented in your business-requirements.md, please upload it."*

### 2. Business Value
- **Source:** PM provides directly OR inherited from `business-requirements.md`
- **What's required:** Why the organization should invest in this — strategic alignment, revenue impact, cost savings, user satisfaction, or competitive positioning
- **If missing:** Ask: *"I need to understand the business value. Why should the team build this now? What strategic goal does it serve?"*

### 3. Success Metrics
- **Source:** PM provides directly OR inherited from `business-requirements.md`
- **What's required:** At least one measurable metric with a target. SMART format preferred.
- **If missing:** Ask: *"What does success look like for this feature? I need at least one measurable metric with a target to proceed."*

### 4. State Coverage

Every use case in the spec must explicitly cover four state modes with **specified product-level behavior**. This gate exists because the most common QA-flagged spec gaps are missing decisions about non-happy-path states — not test coverage gaps, but actual product decisions the PM never made.

The four required state modes for every use case:

1. **Loading state** — what the user sees during async operation (e.g., "skeleton placeholder shown for list items", "spinner on button replaces label")
2. **Permission/access denial** — what happens when the user lacks entitlement (e.g., "premium content gated behind Subscribe prompt", "guest user redirected to Login")
3. **Lifecycle behavior** — explicit behavior on:
   - Process death and warm resume (does the state restore? from which point?)
   - App backgrounding and foregrounding (does activity continue? does data refresh?)
   - Network change (online → offline → online)
   - Locale change mid-session (do labels update immediately or on next fetch?)
4. **Boundary violation** — what happens at min/max limits or beyond (e.g., "carousel scrolls back to first item after last", "input rejected with inline validation when over max length")

**What counts as covered:** The spec must specify the behavior in product terms — e.g., *"show error toast and retain state"*, *"redirect to login screen"*, *"render skeleton placeholders"*. Engineering may choose the implementation.

**What does NOT count as covered:**
- Saying "engineering decides" or "graceful degradation per platform standards"
- Leaving the state unmentioned
- "TBD" or "to be determined"
- Generic statements like "handle errors appropriately"

**N/A is acceptable when justified.** If a state is genuinely not applicable to a use case (e.g., "Loading state — N/A: this is a synchronous client-side action with no async dependency"), state it explicitly with rationale.

**If the PM hasn't decided:** Stop and ask. Example: *"For UC-003 (Accessing a paid item), I need to know: when a guest user taps a paid item, what behavior do you want? Options: (a) inline gating prompt, (b) redirect to a Subscribe screen, (c) bottom sheet with Subscribe CTA. This is a product decision I cannot make."*

**These are blocking gates.** Unlike other missing information (where the skill makes assumptions and proceeds), the spec cannot be written without all four. If the PM says "I'll add these later," Claude should respond: *"These are foundational to the spec — every use case, acceptance criterion, and priority decision flows from them. I can help you draft them now if you'd like."*

**What is NOT a hard gate (engineering's call):**
- Failure paths for upstream API errors (timeout, 5xx, malformed responses) — engineering applies platform defensive defaults unless the PM has a specific product reason to override
- Empty/null/missing data from a single field — engineering applies defensive defaults unless the spec calls out a product rule

---

## Process

### Step 1: Read the Repository

Use the `view` tool to read documents in this priority order:

1. `business-requirements.md` (feature folder) — check for hard gates first
2. `product-constitution.md` (core) — principles, authority matrix, quality checklists
3. `product-overview.md` (core) — current features, user roles, architecture
4. `product-as-is.md` (core) — current state for base platform, existing API endpoints, technical details
5. `product-research.md` (feature folder) — user research, if present
6. `product-references/design-guidelines.md` (core) — for UX requirements
7. `product-references/accessibility-guidelines.md` (core) — for accessibility requirements
8. `product-references/legal-guidelines.md` (core) — for compliance requirements
9. `product-strategy.md` (core) — for positioning and persona context
10. `platform-constraints-{platform}.md` (external, per platform) — if provided by PM

After reading, verify the four hard gates are satisfied. If not, stop and ask.

### Step 2: Gather Missing Details

Ask focused questions to fill gaps. Limit to 3-5 high-impact questions — don't dump a laundry list.

**Do not ask if you can infer from documents.** If `product-research.md` describes user pain points, don't ask "what problem are you solving?" If `product-overview.md` describes user roles, don't re-ask who the target users are.

**Always needed (ask if not already clear from docs):**
- Feature name and primary goal
- Must-have vs. nice-to-have requirements
- What's explicitly out of scope
- **Which platforms are in scope for this feature?** For each non-base platform, ask: *"Do you have a platform constraints file for [platform]? If so, please provide the path or upload it."* If no platform constraints are provided, confirm: *"I'll write this spec for the base platform only. Platform-specific variations can be added later when constraint files are available."*

**Ask if relevant:**
- Third-party integrations?
- Known risks or organizational constraints?

### Step 3: Write the Specification

Create the spec using the template structure below. Save as `product-spec.md`.

### Step 4: Review Against Quality Criteria

Before presenting the spec, check every item in the Quality Checklist. Fix issues — don't just note them.

---

## Specification Template

### 1. Title & Introduction
- **Feature Name**: Clear, descriptive, unique
- **Version**: 1.0 for new features
- **Date**: Current date
- **Owner**: Product owner (ask PM if not clear)
- **Overview**: 2-4 sentences that anyone in the company can understand. What is this? Why does it matter? Who benefits?

If a Product Constitution exists, the overview should connect to stated mission/vision.

### 2. Context & Background

**Background:** Current state of the product relevant to this feature. Reference `product-overview.md` and `product-as-is.md` for existing capabilities.

**Problem Definition:** 🚫 **HARD GATE** — Must come from PM or `business-requirements.md`. Do not fabricate.

> **Bad:** "Users find it hard to discover content."
> **Good:** "Users on low-end devices experience 4.2s average load time on the main feed, leading to a 38% bounce rate before first interaction. 67% of churned users cited 'slow loading' in exit surveys (User Research, Q3 2025, n=1,200)."

**Business Value:** 🚫 **HARD GATE** — Must come from PM or `business-requirements.md`. Do not fabricate.

**Success Metrics:** 🚫 **HARD GATE** — Must come from PM or `business-requirements.md`. Do not fabricate.

| Metric | Type | Baseline | Target | Timeline |
|--------|------|----------|--------|----------|
| Content discovery rate | Primary | 62% | 85% | 90 days post-launch |
| Avg time to first play | Primary | 12s | 4s | 90 days post-launch |
| App crash rate on feature screens | Counter | 0.3% | No increase >0.1% | 30 days post-launch |

Always include at least one **counter metric** — something you're watching to ensure the feature doesn't cause unintended harm.

### 3. User Personas & Journeys

#### Personas

**Source rule:** Derive personas ONLY from `product-research.md`. If `product-research.md` is not present or does not contain persona-relevant data, ask the PM for persona inputs. Do not invent personas.

If personas are available, present as tight tables:

| Field | Description |
|-------|-------------|
| Name & Role | Descriptive archetype (e.g., "Rahul — Daily Commuter, Tier-2 City") |
| Context | Demographics, device, connectivity, relevant background |
| Goals | What they want to accomplish with this feature |
| Pain Points | Current challenges (cite research) |
| Behaviors | How they currently work around the problem |
| Tech Comfort | Low / Medium / High |
| Usage Frequency | Daily / Weekly / Monthly / Occasional |

#### User Journeys

**Source rule:** Build user journeys from `product-as-is.md` and `product-overview.md`. These documents describe the current product state for the base platform and should contain API endpoint names, screen flows, and system interactions.

**API endpoint rules:**
- Where `product-as-is.md` contains API endpoint names for a journey step, use them in the sequence diagram (e.g., `GET /api/v1/resource/{id}`)
- Where a journey step clearly requires an API that is NOT present in `product-as-is.md` (i.e., it's a new capability), add the flag `[API_TBD]` for engineering to define
- Do not invent endpoint names — use what's documented or flag as TBD

#### Platform Variations in Journeys

Each feature has **one primary user journey** based on the base platform. Platform deviations are represented as **variations within the same journey**, not as entirely separate journeys.

**Minor deviations** (a step changes but the overall flow is the same): Use `alt` or `opt` blocks inline in the Mermaid diagram with a platform flag.

**Major deviations** (an entirely different sub-flow for a platform): Add a separate sub-journey under the same use case, clearly labeled with the platform flag.

**Platform flag format:** `[Platform Name]` — e.g., `[FeaturePhone]`, `[iOS]`, `[LowEndAndroid]`, `[FeaturePhone]`

**Example — base journey with inline platform variations:**

```mermaid
sequenceDiagram
    actor User
    participant App as App
    participant API as Backend API
    participant Service as Domain Service
    participant ScreenB as Detail Screen

    User->>App: Tap item on List Screen
    App->>API: GET /api/v1/resource/{id}/details
    API->>Service: Fetch resource details
    Service-->>API: Resource details
    API-->>App: Details response
    App->>ScreenB: Open detail
    ScreenB-->>User: Resource shown

    alt [FeaturePhone] D-pad navigation
        User->>App: Navigate to item using D-pad, press Select
        App->>API: GET /api/v1/resource/{id}/details
        Note over App,ScreenB: Simplified layout (no rich detail view)
    end

    Note over User,ScreenB: [API_TBD] — Log open event for analytics
```

**Example — major deviation as separate sub-journey:**

> **UC-003a: Open Resource — Base Platform**
> *(primary journey as above)*
>
> **UC-003b: Open Resource — [FeaturePhone/RTOS]**
> This platform does not support the rich detail view. The resource opens in a simplified full-screen layout. User exits via the back key. No inline previews.
> *(separate Mermaid diagram for this flow)*

**If no platform constraints were provided**, the spec states: *"This spec covers the base platform only. Platform-specific variations will be added when platform constraint files are provided."*

**Must include in all journeys:**
- Happy path (primary flow)
- Key error/edge conditions
- API endpoints from `product-as-is.md` where identified
- `[API_TBD]` flags where new APIs are needed
- Platform variation blocks where platform constraints indicate deviations
- Actor definitions matching existing product conventions

### 4. Use Cases & Acceptance Criteria

#### Grouping and Structure

Group use cases **by user flow** (a flow may span multiple screens). Each use case:

| Field | Content |
|-------|---------|
| **ID** | UC-001 |
| **Title** | Descriptive name of the flow |
| **Priority** | Must Have / Should Have / Nice to Have |
| **Actor** | Which persona(s) |
| **Preconditions** | What must be true before this flow starts |
| **Description** | What happens (2-4 sentences) |
| **Acceptance Criteria** | Given/When/Then format — product-level, QA-derivable |

#### Acceptance Criteria: The QA Derivation Standard

Acceptance criteria must be written so that a QA engineer can directly derive test cases in this structure:

```
TC ID | Screen/Feature | Summary | Pre-conditions | Test Steps | Expected Result
```

This means each acceptance criterion must contain:

1. **A clear precondition** (maps to QA's "Pre-conditions" column)
2. **A specific user action** (maps to QA's "Test Steps")
3. **An observable, verifiable outcome** (maps to QA's "Expected Result")

**Acceptance criteria are product-level — no element IDs, no automation details.** QA derives those. But the criteria must be precise enough that QA doesn't need to guess what "works correctly" means.

**Format:** Given/When/Then, with validation, constraints, and fallback woven in — not in separate sections.

**Example — showing how QA derives test cases from the spec:**

Spec acceptance criterion:
> **Given** a logged-in user is on the Feed screen with items loaded,
> **When** the user taps an item card,
> **Then** (1) the Detail screen opens within 2 seconds, (2) the item's full details are shown, (3) the primary action button is visible, (4) if the details fail to load within 5 seconds, an error message is shown with a "Retry" option.

QA derives from this:
| TC ID | Screen/Feature | Summary | Pre-conditions | Test Steps | Expected Result |
|-------|---------------|---------|---------------|------------|-----------------|
| Feed_TC01 | Feed screen | Verify detail opens after tapping item | User logged in, Feed loaded | Tap item card | Detail screen opens, details shown |
| Feed_TC02 | Feed screen | Verify primary action visible | User logged in, on Detail screen | Observe Detail screen | Primary action button visible |
| Feed_TC03 | Feed screen | Verify load failure shows retry | User logged in, item tap, no network | Tap item card, wait 5s | Error message with Retry option shown |

**What makes criteria QA-derivable:**
- Specific screen/state as precondition (not just "user is logged in")
- Single user action per When clause
- Numbered, independently verifiable outcomes in Then clause
- Error/failure path included alongside happy path
- Measurable thresholds where applicable (time, count, size)

**Bad — not QA-derivable:**
> "Given a user is on the home screen, when they interact with the banner, then it should work as expected."

**Good — QA-derivable:**
> **Given** a logged-in user is on the home screen and a dismissible banner is visible,
> **When** the user taps the close (X) icon on the banner,
> **Then** (1) the banner disappears within 500ms, (2) the content below shifts up to fill the space, (3) the banner does not reappear until the next app launch.

#### Required State Coverage (Hard Gate #4)

Every use case must explicitly cover four state modes as inline Given/When/Then blocks. This is the structural enforcement of Hard Gate #4. **Do not put these in a separate section** — they belong inside the use case they relate to.

**1. Loading state** — what the user sees during async operation.

> **Given** a logged-in user is on the Feed screen and items are being fetched,
> **When** the item data is loading,
> **Then** (1) skeleton placeholders are shown for each item, (2) the bottom navigation remains interactive, (3) tapping a placeholder is a no-op.

**2. Permission/Access denial** — what happens when the user lacks entitlement.

> **Given** a guest user is on the Feed screen,
> **When** the user taps a paid item card,
> **Then** (1) an inline gating prompt appears with the heading "Subscribe to access", (2) the prompt shows a "Log in" CTA and a "Subscribe" CTA, (3) tapping outside the prompt dismisses it and returns the user to the Feed.

**3. Lifecycle behavior** — process death/warm resume, app backgrounding, network change, locale change.

> **Given** a logged-in user has an item open on the Detail screen and the app is backgrounded for >5 minutes (process death triggered),
> **When** the user re-launches the app,
> **Then** (1) the app lands on the Feed screen, (2) the Detail screen does not auto-restore, (3) the previously viewed item appears in the Recently Viewed list.

**4. Boundary violation** — what happens at min/max limits or beyond.

> **Given** a logged-in user is on a list with exactly 10 items (the See All threshold),
> **When** the list renders,
> **Then** (1) all 10 items are shown inline, (2) no See All link is shown, (3) scroll reveals all items without pagination.

**N/A is acceptable when justified.** If a state mode genuinely doesn't apply to a use case, declare it explicitly:

> *"Loading state — N/A: This is a synchronous client-side toggle with no async dependency."*

**Other edge cases relevant to the use case** — covered inline as additional Given/When/Then blocks, but NOT subject to the hard gate:

- Network failure or timeout mid-operation (engineering applies defensive defaults unless the spec calls out a specific product rule)
- Empty/null data from a single field (engineering applies defensive defaults)
- Concurrent actions (covered if there's a product decision to make)

**The skill must NOT enumerate every input-validation case or every HTTP status code.** That's QA's decomposition matrix territory. The spec covers the product rule (e.g., "the verification code is 6 digits, expires in 5 minutes") and lets QA derive the test scenarios.

#### Platform-Specific Acceptance Criteria

When platform constraints change the acceptance criteria for a use case, add platform-flagged criteria under the same use case — not in a separate section.

**Format:** Prefix the Given clause with the platform flag.

**Example:**

> **Given** `[Base]` a logged-in user is on the home screen and a dismissible banner is visible,
> **When** the user swipes the banner from right to left,
> **Then** (1) the banner dismisses within 500ms, (2) the content shifts up.
>
> **Given** `[FeaturePhone]` a logged-in user is on the home screen (no swipe gesture — not supported on this platform),
> **When** the user presses the Down key to navigate,
> **Then** (1) focus moves to the first item with a visible focus indicator, (2) pressing Select opens the item.
>
> **Given** `[LowEndAndroid]` a logged-in user is on the home screen on a low-memory device,
> **When** the user scrolls to an item and taps it,
> **Then** (1) a static placeholder loads first, (2) the full item opens only after explicit tap.

**Rules:**
- Base platform criteria have no flag (or `[Base]` if clarity is needed alongside platform variants)
- Each platform-specific criterion is a complete Given/When/Then — not a partial override
- If a platform does not support a use case at all, note it: *"UC-003 is not applicable on [FeaturePhone] — platform does not support this capability."*
- Platform criteria must be QA-derivable to the same standard as base criteria

#### CMS-Driven Configurability

When any element referenced in the use cases is configured via CMS, the spec must declare it explicitly. CMS configurability is a product decision — engineering needs to know it must be configurable, QA needs to know the boundaries to test, design needs to know the range to accommodate.

**Format:**

| Element | Source | Default | Min | Max | Notes |
|---------|--------|---------|-----|-----|-------|
| Carousel item count | CMS | 10 | 5 | 15 | Per rail |
| First-rail auto-rotation interval | CMS | 5s | 3s | 10s | — |
| See All threshold | CMS | 10 items | 5 | 20 | Above threshold, See All link appears |
| Premium gating prompt copy | CMS | — | — | — | Text owned by Marketing CMS, not a code constant |

**Rules:**
- For non-CMS elements (hardcoded in the app), do not list them here — they're product rules and live in the use case.
- For CMS-driven elements, the spec specifies the **product rule** (default + bounds). The exact CMS field name and admin UI is engineering's call.
- Do not enumerate every CMS-driven copy string. Acknowledge the category (e.g., "All marketing copy on this screen is CMS-driven via the Marketing CMS") and let design/marketing own the strings.

### 5. UX Requirements

**Source rule:** Base all UX requirements on `design-guidelines.md` from `core/product-references/`. Reference specific guidelines by name or section.

**Usability:** Specific, measurable targets. Reference design guidelines for interaction patterns.

**Responsiveness:** Specify behavior per platform/device tier if `product-strategy.md` or `product-overview.md` defines platform tiers.

**Performance:**

Base platform targets:

| Metric | Target |
|--------|--------|
| Screen load time | < 2s on 3G |
| Interaction response | < 200ms |
| API response time | < 500ms (p95) |

If platform constraint files define different performance thresholds, add a platform-specific performance table:

| Metric | Base | [LowEndAndroid] | [FeaturePhone] |
|--------|------|-------------|---------|
| Screen load time | < 2s on 3G | < 4s on 3G | < 5s on 2G |
| JS bundle size | < 300KB gzip | < 150KB gzip | < 80KB gzip |
| Interaction response | < 200ms | < 400ms | < 500ms |

If platform constraints indicate certain UX elements are unavailable on a platform (e.g., no swipe gestures, no inline previews, no hover states), note these as platform-specific UX exclusions in this section.

Adjust targets based on constitutional quality checklists if available.

**Accessibility:** Base on `accessibility-guidelines.md` from `core/product-references/`. Specify WCAG level, keyboard navigation, screen reader compatibility, color contrast ratios, touch targets, focus indicators.

### 6. Third-Party Integrations

For each integration:

| Field | Content |
|-------|---------|
| Integration | Name and purpose |
| Type | API / SDK / Webhook / OAuth |
| Data exchanged | What data flows in/out, privacy implications |
| Auth flow | How authentication works |
| Fallback behavior | What happens when this integration is unavailable |
| Performance impact | Timeout handling, retry logic, SLAs |

**Fallback behavior is mandatory.** Every integration must define degraded-mode behavior with clear user-facing messaging.

### 7. Assumptions & Risks

**Assumptions:** Categorize as User / Business / Technical. For each, note the impact if the assumption is wrong.

**Risks:** Use a risk matrix:

| Risk | Category | Likelihood | Impact | Mitigation | Owner |
|------|----------|-----------|--------|------------|-------|
| Stream CDN latency in Tier-2 cities | Technical | Medium | High | Pre-warm CDN edges, implement adaptive bitrate | Engineering |

If a Product Constitution exists, cross-reference its principles to identify conflicts. Highest-priority constitutional principles → highest-priority risks.

If the feature affects protected user groups, include safeguarding risks and verify regulatory compliance from `legal-guidelines.md`.

### 8. Out of Scope

Be explicit. For each excluded item:
- What's excluded
- Why (constraint, priority, complexity, or principle-based rationale)
- Whether it's a candidate for future work

> **Bad:** "Offline access is out of scope."
> **Good:** "Offline access is out of scope for v1. Rationale: it requires separate rights negotiation with content partners (3-month lead time). User research shows offline is a top-5 request but behind higher-priority reliability work. Candidate for v2 pending partner agreements."

### 9. Appendix

- **Glossary:** All product-specific terms + new feature terms. Maintain consistency with existing product terminology from `product-overview.md`.
- **References:** All source documents used, with specific section citations where applicable. If constitutional principles informed decisions, cite the specific articles/sections.
- **API Summary:** Table of all API endpoints referenced in user journeys — existing endpoints (from `product-as-is.md`) and new endpoints flagged `[API_TBD]`.

| Endpoint | Method | Source | Status |
|----------|--------|--------|--------|
| /api/v1/content/{id}/details | GET | product-as-is.md §3.2 | Existing |
| /api/v1/content/{id}/play-event | POST | — | [API_TBD] |

- **Change Log:** Version history with date, author, and description of changes.

### 10. Stakeholder Sign-off

Three approvals required at the same level: **Product Lead**, **Engineering Lead**, and **QA Lead**. All three are peers — no sequential ordering. No Design Lead approval needed.

| Role | Name | Status | Date |
|------|------|--------|------|
| Product Lead | | Pending | |
| Engineering Lead | | Pending | |
| QA Lead | | Pending | |

If the Product Constitution defines an authority matrix with different approval requirements for certain feature types (e.g., privacy/security changes needing additional reviewers), note those additional requirements.

---

## Quality Checklist

Run through every item before finalizing. Fix issues — don't just note them.

### Hard Gates Verified
- [ ] Problem Definition present (from PM or business-requirements.md) — not fabricated
- [ ] Business Value present (from PM or business-requirements.md) — not fabricated
- [ ] Success Metrics present (from PM or business-requirements.md) — not fabricated
- [ ] State Coverage: every use case has all four state modes (loading, access denial, lifecycle, boundary violation) with specified product-level behavior — or N/A with rationale

### Scope Boundaries (the redundancy check)
- [ ] Spec contains final approved exact copy strings (button text, error messages, status text, CTA text) sourced from Design's copy deck — no `[COPY_TBD]` placeholders at sign-off
- [ ] Spec does NOT specify visual mock details (dimensions, colors, exact icon positions) — design owns visuals
- [ ] Spec does NOT specify marketing/promotional copy on banners or merchandising surfaces — design/marketing owns
- [ ] Spec does NOT specify API request/response schemas — engineering owns
- [ ] Spec does NOT specify element IDs or automation hooks — QA owns
- [ ] Spec does NOT specify implementation details (algorithms, library choices) — engineering owns
- [ ] Spec does NOT enumerate every input validation case or every HTTP status code — QA's decomposition matrix territory
- [ ] CMS-driven elements are declared with default + min + max bounds
- [ ] No section duplicates content that belongs in another team's artifact

### Completeness
- [ ] All 10 sections have substantive content (not just headers)
- [ ] No placeholders like [TBD], [TODO], or empty brackets remain (except `[API_TBD]` flags which are intentional)
- [ ] Every use case has testable acceptance criteria in Given/When/Then format
- [ ] Success metrics have baselines, targets, and timelines
- [ ] Every risk has a mitigation strategy and owner
- [ ] Every integration has defined fallback behavior
- [ ] Out of scope items have rationale
- [ ] API summary table in appendix lists all endpoints (existing + TBD)

### Platform Coverage
- [ ] Spec states which platforms are in scope
- [ ] If platform constraints were provided: every in-scope platform has flagged variations in user journeys, acceptance criteria, UX, and/or performance where deviations exist
- [ ] If platform constraints were NOT provided: spec explicitly states it covers the base platform only
- [ ] Platform-specific acceptance criteria are complete Given/When/Then (not partial overrides)
- [ ] If a use case is not applicable on a platform, it is noted with rationale
- [ ] Platform-specific performance targets are documented if constraint files defined them

### QA Derivability
- [ ] Every acceptance criterion has a clear precondition, user action, and verifiable outcome
- [ ] Criteria are product-level (no element IDs, no automation details)
- [ ] A QA engineer could derive TC ID, Screen/Feature, Summary, Pre-conditions, Steps, and Expected Result from each criterion
- [ ] Validation behavior is woven into use cases (not in a separate section)
- [ ] Constraints are woven into use cases (not in a separate section)
- [ ] Fallback behavior is woven into use cases (not in a separate section)
- [ ] All four required state modes are covered inline under each use case (or N/A with rationale)

### Clarity
- [ ] A new team member could understand this spec without additional context
- [ ] Technical terms are defined in the glossary
- [ ] Acceptance criteria are unambiguous — two QA engineers would test them the same way
- [ ] Success metrics are measurable with existing or planned instrumentation
- [ ] Mermaid diagrams are syntactically valid and clearly labeled

### Traceability
- [ ] Problem definition traces to business-requirements.md or PM input
- [ ] Business value traces to business-requirements.md or PM input
- [ ] Success metrics trace to business-requirements.md or PM input
- [ ] Personas trace to product-research.md or PM input (not fabricated)
- [ ] User journeys use API endpoints from product-as-is.md (or flagged [API_TBD])
- [ ] Platform variations trace to specific platform-constraints-{platform}.md files
- [ ] UX requirements reference design-guidelines.md
- [ ] Accessibility requirements reference accessibility-guidelines.md
- [ ] Legal/compliance requirements reference legal-guidelines.md
- [ ] Assumptions are clearly distinguished from verified facts

### Constitutional Alignment (if constitution provided)
- [ ] Feature serves stated mission and vision
- [ ] Aligns with core principles (conflicts documented with resolution rationale)
- [ ] Principle priority order respected for trade-offs
- [ ] User rights upheld
- [ ] Quality checklists translated into acceptance criteria
- [ ] Safeguarding measures included for vulnerable users (if applicable)
- [ ] Privacy practices align with constitutional standards

---

## Writing Style

**Be specific, not vague.** Replace "fast" with "< 200ms." Replace "easy to use" with "completable without help in under 2 minutes." Replace "secure" with the specific security measures.

**Use active voice.** "The system sends a notification" not "A notification is sent by the system."

**Write as a product document.** The tone should be narrative — explaining "why" alongside "what." Not a QA test plan (mechanical, dry) and not a requirements spreadsheet (just bullets). The same spec will be read by Product Lead, Engineering Lead, and QA.

**Use tables for structured data.** Metrics, risks, integrations, and personas are clearer in tables than in prose.

**Use Mermaid diagrams for flows.** Sequence diagrams for user journeys (with API endpoints), flowcharts for decision logic.

**Quantify everything you can.** If you can't quantify, say so explicitly: "Target TBD — requires baseline measurement in first 30 days."

---

## Handling Conflicts and Gaps

**Conflicts between documents:**
1. Flag the conflict to the user with both versions quoted
2. Explain the implications for the spec
3. Ask which takes precedence (or propose a resolution)
4. Document the resolution and rationale in the spec

**Missing information (non-hard-gate):**
1. Make a reasonable assumption
2. Mark it clearly: *"Assumption: [X]. Impact if wrong: [Y]. Validation needed: [Z]."*
3. Do NOT block the entire spec for one missing data point

**Missing hard gate information:**
1. Stop and ask the PM explicitly
2. Do NOT fabricate problem definitions, business value, or success metrics
3. Offer to help the PM draft these if they need assistance

**Conflicting constitutional principles:**
1. Apply the priority order defined in the constitution
2. Document the trade-off: which principle was prioritized and why
3. Note what mitigation was applied for the deprioritized principle

---

## Output Format

1. Create the spec as `product-spec.md` in `/home/claude/`
2. If the user requests `.docx` format, also use the docx skill to create a formatted Word document
3. Copy final version to `/mnt/user-data/outputs/`
4. Use `present_files` tool to share with the user
5. Provide a brief summary (3-5 sentences) of key decisions, any `[API_TBD]` flags for engineering, any `[COPY_TBD]` flags awaiting Design's copy deck (must be resolved before sign-off), and items requiring PM validation — do NOT recite the entire spec back

---

## Common Pitfalls

| Pitfall | What to do instead |
|---------|-------------------|
| Fabricating problem definition, business value, or success metrics | These are hard gates. Stop and ask the PM. |
| Skipping the State Coverage gate | Every use case needs loading + access denial + lifecycle + boundary violation behavior — or explicit N/A with rationale. |
| Inventing personas without research | Derive from product-research.md only. If absent, ask PM. |
| Inventing API endpoint names | Use endpoints from product-as-is.md. Flag new ones as [API_TBD]. |
| Writing acceptance criteria that aren't QA-derivable | Every criterion needs: precondition, user action, verifiable outcome. |
| Putting validation/constraints/fallback in separate sections | Weave them into the relevant use cases as additional Given/When/Then. |
| Specifying copy without sourcing from Design's copy deck | Spec must include exact functional copy — error messages, button labels, status text, CTA text — final approved strings sourced from Design's copy deck. Copy is required at sign-off. |
| Specifying visual mock details (dimensions, colors, exact icon positions) | Design owns visuals. Spec specifies functional intent only. |
| Specifying API request/response schemas | Engineering owns. Spec covers product behavior only. |
| Specifying element IDs or automation hooks | QA owns. Spec is product-level. |
| Enumerating every HTTP status code response | QA's decomposition matrix territory. Spec says "on API failure, show error with retry; on session expiry, redirect to login." |
| Enumerating every input validation case | QA's decomposition matrix territory. Spec specifies the rule (e.g., "username 3-20 alphanumeric"); QA enumerates the test cases. |
| Forgetting to declare CMS-driven elements | Any value configured by CMS must appear in the CMS Configurability table with default + bounds. |
| Becoming redundant with QA's test catalog | Remember: spec captures product decisions; QA enumerates test scenarios. They are different artifacts. |
| Blocking on missing non-gate documents | Proceed with what you have; note assumptions. |
| Asking 15 questions upfront | Ask 3-5 high-impact questions; infer the rest from docs. |
| Ignoring design-guidelines.md for UX requirements | UX section must be grounded in design-guidelines.md. |
| Skipping counter metrics | Always include at least one "what could go wrong" metric. |
| Missing QA Lead from sign-off | Three peer-level approvals required: Product Lead, Engineering Lead, QA Lead. No Design Lead. |
| Leaving generic placeholders | Complete every section; mark uncertainties as explicit assumptions. |
| Referencing product-timeline.md | Skip this file. It's release history, not spec input. |
| Writing separate specs per platform | One spec per feature. Platform variations are flagged inline. |
| Assuming base platform applies everywhere | Ask which platforms are in scope. Request constraint files. |
| Writing partial Given/When/Then for platform overrides | Each platform-flagged criterion must be a complete Given/When/Then. |
| Forgetting to state "base platform only" when no constraints provided | If PM doesn't provide constraint files, say so explicitly in the spec. |