---
name: spec-analyser
description: >
  Analyse a product_spec.md and produce a system-level decomposition with User Stories
  grouped by impacted service. Cross-references the spec against OpenAPI YAML files and
  product-as-is.md to identify every impacted system and generate actionable engineering
  User Stories with descriptions, user journeys, acceptance criteria, success metrics,
  API endpoints, and NFRs. Use this skill whenever the user says "/spec-analyse",
  "analyse spec for systems", "generate user stories from spec", "decompose spec into
  stories", "system-level analysis", "break down spec by service", "create engineering
  stories from spec", or mentions wanting to transform a product spec into actionable
  engineering work items per system. Also trigger when the user references a feature code
  and asks for user stories, system stories, or engineering decomposition.
  This skill bridges product specs and engineering execution — it outputs one set of User
  Stories per impacted system, each with API endpoints, acceptance criteria, and NFRs.
---

# Spec Analyser Skill

## Purpose

Transform a `product_spec.md` into a system-level decomposition that engineering teams can immediately work from. The output is a structured `spec-impacted-systems-analysis.md` file that:

1. Identifies every backend service, frontend module, CMS component, and infrastructure element impacted by the feature
2. Produces **User Stories per impacted system** — each with a description, user journeys, acceptance criteria, success metrics, API endpoints, and non-functional requirements
3. Maps traceability from every product-spec Use Case (UC-xxx) to the system-level stories that implement it

The output reduces ambiguity between product and engineering, eliminates "what does this mean for my service?" questions, and provides a ready-to-execute breakdown that can be used as work items in any project management tool.

**Where this fits in the product development workflow:**

```
PM writes spec (product-spec-writer)
  → Spec is reviewed (product-spec-analyser)
  → Impact analysis mapped (impact skill)
  → **Spec decomposed into system User Stories (this skill)**
  → Engineering picks up stories
```

## When to Use This Skill

- A `product_spec.md` has been written and approved, and engineering needs actionable work items
- Someone asks to "break down a spec", "decompose a spec by service", or "generate user stories from a spec"
- Before sprint planning — to provide engineering leads with a per-service story breakdown
- After an impact analysis has been performed (leverages `impact_analysis.md` as an accelerator, but can also run independently)

---

## Trigger

```
/spec-analyse <feature-code>
```

**Examples:**
- `/spec-analyse FEAT-005`
- `/spec-analyse FEAT-001`
- `Generate user stories from FEAT-003 spec`
- `Break down FEAT-001 by service`

**Parameters:**

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `feature-code` | Yes | The feature code to analyse (matches folders in `epics/`) | `FEAT-005` |

---

## Configuration

Before using this skill, configure these values for your product. Replace placeholders with your actual values.

| Setting | Value | Notes |
|---------|-------|-------|
| **Organization** | `{your-org}` | Your source control org (e.g., GitHub org, ADO org) |
| **Project** | `{your-project}` | Your project name |
| **Product Repo** | `{your-product-repo}` | Repository containing specs and context docs |
| **Product Repo Branch** | `main` | Branch to read specs from |
| **Spec Filename** | `product_spec.md` | The spec file to analyse |
| **Output Filename** | `spec-impacted-systems-analysis.md` | Analysis output |

---

## Repository Structure

The skill expects documents organized in a product repository with the following structure:

```
core/
├── product-constitution.md      # Vision, ordered principles, authority matrix, quality checklists
├── product-as-is.md             # Current product state — feature inventory, existing capabilities
├── product-overview.md          # Features, user roles, capabilities
├── product-platforms.md         # Platform constraints, capabilities, and differences (if multi-platform)
├── product-strategy.md          # Positioning, segmentation, competitive landscape
└── product-references/          # May not exist yet
    ├── accessibility-guidelines.md
    ├── legal-guidelines.md
    └── design-guidelines.md

openapi/                         # Backend OpenAPI 3.0 specs for all microservices (CANONICAL source)
├── {service-a}/openapi.yaml     # One folder per service — auto-discovered
├── {service-b}/openapi.yaml
└── ...

epics/{epic-folder}/{feature-folder}/
├── product_spec.md              ← INPUT (this is what the skill analyses)
├── impact_analysis.md           ← OPTIONAL accelerator (if impact analysis has already been performed)
├── business_requirements.md     # For success metrics alignment
├── product_research.md          # For persona context
└── spec-impacted-systems-analysis.md  ← OUTPUT (this is what the skill produces)
```

**Notes:**
- `product-as-is.md` documents the current product state as a baseline. All platform-specific differences (if applicable) are documented in `product-platforms.md`.
- `product-platforms.md` is only relevant if the product targets multiple platforms. If single-platform, this file may not exist — that's fine.
- `product-timeline.md` may exist in `core/` but is a release history file. The skill does not need to read or reference it.
- The `openapi/` folder contains one subfolder per microservice. The skill auto-discovers services from these specs — no hardcoded service list is needed.

---

## Phase 0: Discover System Architecture

Unlike hardcoded service tables, this skill **auto-discovers** the system architecture from the repository. This makes it work for any product regardless of how many services exist.

### Step 0.1: Scan for OpenAPI Specs

Scan the `openapi/` folder for all `openapi.yaml` or `openapi.json` files. For each file found:

1. Read the `info.title` field → this becomes the **service name**
2. Read the `info.description` field → this becomes the **service responsibility**
3. Read the `servers` field → extract the base URL(s)
4. Read all `paths` → build the endpoint inventory for this service
5. Read `components/schemas` → build the data model inventory

### Step 0.2: Build the Service Table

From the discovered OpenAPI specs, construct a dynamic service table:

| # | Service | Folder | Key Responsibility | Endpoint Count |
|---|---------|--------|--------------------|---------------|
| 1 | {from info.title} | {folder name} | {from info.description} | {count of paths} |
| 2 | ... | ... | ... | ... |

### Step 0.3: Identify Non-API Systems

In addition to the services discovered from OpenAPI specs, check for these common system types that may not have OpenAPI specs:

| System Type | How to Identify | Typical Responsibility |
|-------------|----------------|----------------------|
| **Frontend App(s)** | Ask user or check for frontend repos referenced in docs | Client-side UI, user interactions |
| **CMS / Admin UI** | Ask user or check for CMS references in product-as-is.md | Content management, editorial tools |
| **Scheduled Jobs / Cron** | Check for cron/job references in product-as-is.md or OpenAPI specs | Batch processing, data sync |
| **Shared Libraries** | Check for shared/utils references in product-as-is.md | Common types, middleware, utilities |
| **Message Queues / Events** | Check for event/queue references in OpenAPI specs or product-as-is.md | Async communication between services |

Ask the user to confirm or supplement the discovered system list before proceeding.

### Step 0.4: Build Dynamic Domain-to-Service Mapping

Group the discovered endpoints by path prefix and functional domain to create a mapping:

1. Parse all endpoint paths across all services
2. Group by top-level path segment (e.g., `/users/*`, `/payments/*`, `/content/*`)
3. Map each domain to its owning service (the service whose OpenAPI spec defines those endpoints)
4. Identify cross-cutting endpoints that appear in multiple services

This replaces the need for a hardcoded domain-to-service mapping table.

### Step 0.5: Generate Service Abbreviations

For User Story IDs, generate a 2-5 character abbreviation for each discovered service:

**Rules:**
1. Take the most distinctive word from the service name
2. Uppercase the first 2-5 characters
3. If collision occurs, extend the abbreviation
4. Frontend app always uses `FE`

**Examples:**
| Service Name | Abbreviation |
|-------------|-------------|
| user-service | USR |
| payment-service | PAY |
| notification-service | NOTIF |
| order-service | ORD |
| inventory-service | INV |
| config-service | CFG |
| Frontend App | FE |
| CMS Service | CMS |
| Cron Jobs | CRON |

Present the abbreviation table to the user for confirmation before generating stories.

---

## User Story ID Convention

Every User Story follows the convention: **`US-{FEAT_CODE}-{SVC_ABBREV}-{NNN}`**

- `{FEAT_CODE}` — the feature code (e.g., `FEAT005`)
- `{SVC_ABBREV}` — the service abbreviation from Phase 0.5 (e.g., `USR`, `PAY`, `FE`)
- `{NNN}` — three-digit sequence number (e.g., `001`, `002`)

**Examples:**
- `US-FEAT005-USR-001` — First user story for user-service in FEAT-005
- `US-FEAT003-PAY-002` — Second user story for payment-service in FEAT-003
- `US-FEAT001-FE-003` — Third user story for Frontend App in FEAT-001

---

## Process

### Phase 1: Parse Input and Locate Spec

Extract `<feature-code>` from the user's command. Normalise to uppercase (e.g., `feat-005` → `FEAT-005`).

**How to find the spec:**
1. Search the `/epics` folder in the product repo for a folder whose name contains the feature code
2. Read `product_spec.md` from the matched folder
3. If no match found, list available feature codes from all epic folders and ask the user to retry

**Also check for these optional files in the same folder:**
- `impact_analysis.md` — if present, use as an accelerator for system mapping (skip re-deriving what the impact analysis already determined)
- `business_requirements.md` — for success metrics alignment

### Phase 2: Load Context Documents

Read documents in this priority order:

1. `product_spec.md` (feature folder) — **primary input**
2. `impact_analysis.md` (feature folder) — **optional accelerator** — if present, extract the Service Impact Matrix to pre-populate system involvement
3. `core/product-as-is.md` — current state baseline (existing features, capabilities, architecture)
4. `core/product-constitution.md` — ordered principles (for NFR derivation and priority alignment)
5. `core/product-overview.md` — service roles, user roles, architecture
6. `core/product-platforms.md` — platform constraints (if multi-platform product; skip if not present)
7. **Relevant OpenAPI specs** (`openapi/`) — read the service YAML files relevant to the feature's domain using the dynamic mapping from Phase 0

**OpenAPI reading rules:**
- Extract exact endpoint paths (e.g., `GET /users/v2/profile`) — do not paraphrase or simplify
- Note request parameters, headers, and response schema structures relevant to the feature
- If an endpoint's schema references shared models, note the model name for the story's API table
- If the service has both deprecated and current endpoint versions, prefer the current version unless the spec specifically requires the deprecated one
- When both `product-as-is.md` and OpenAPI specs are available, the OpenAPI file takes precedence for endpoint paths and schemas
- If the OpenAPI spec has limitations noted (e.g., "examples unavailable", "schema derived from code"), carry those caveats into the story as engineering notes

### Phase 3: Extract Spec Dimensions

Parse the `product_spec.md` and extract these dimensions:

| Dimension | What to Extract | Where to Look |
|-----------|----------------|---------------|
| **Use Cases** | All UC-xxx entries with titles, priorities, actors, acceptance criteria | Use Cases section |
| **User Journeys** | Sequence diagrams with API endpoint references, actor definitions | Personas & Journeys section |
| **API Summary** | The appendix table listing existing and [API_TBD] endpoints | Appendix |
| **Success Metrics** | Metric name, type, baseline, target, timeline | Context & Background section |
| **Third-Party Integrations** | Integration name, type, data exchanged, fallback behaviour | Integrations section |
| **Platform Differences** | Any platform-specific behaviour, gaps, or constraints noted in the spec | Throughout spec |
| **NFR Targets** | Performance thresholds (load time, response time, etc.) | UX Requirements section |
| **Config/Feature Flags** | Any flags, config keys, or remote settings mentioned | Throughout spec |
| **Personas** | User personas referenced in use cases | Personas section |

### Phase 4: Map Use Cases to Systems

For each Use Case and journey step extracted in Phase 3:

1. **Identify the owning system** using the dynamic domain-to-service mapping from Phase 0
2. **Cross-reference the OpenAPI specs** to confirm endpoint existence and extract exact paths, methods, request/response schemas
3. **Cross-reference `product-as-is.md`** for current-state behaviour of the same domain
4. **Classify each system's involvement:**

| Involvement | Definition | Stories Required? |
|-------------|-----------|-------------------|
| **New Logic** | New endpoints, new business logic, new data models, new UI components | Yes |
| **Modified Logic** | Changes to existing endpoints, schemas, or logic | Yes |
| **Consumed** | Reads existing data/APIs without changes needed | No (listed in Consumed Systems table) |

**Mapping algorithm:**
- For each API endpoint in the spec's user journeys and API summary table → look up which OpenAPI YAML it belongs to → that identifies the owning service
- For `[API_TBD]` endpoints → use the dynamic domain-to-service mapping to assign the most likely owning service based on path prefix and domain
- For non-API concerns:
  - Frontend UI changes → **Frontend App**
  - Admin/editorial management → **CMS / Admin systems**
  - Scheduled/batch jobs → **Cron / Job systems**
  - Feature flags / config → **Config service** (if one exists) or the owning service
  - Shared types / middleware → **Shared libraries** (if applicable)

**If `impact_analysis.md` exists:**
Use its Service Impact Matrix as a starting point. The impact analysis has already mapped which systems are High/Medium/Low/None. This skill goes further by generating full User Stories for each system, but the impact classification accelerates Phase 4.

### Phase 5: Generate User Stories Per System

For each system classified as **New Logic** or **Modified Logic**, generate User Stories.

**Story generation rules:**
1. **One story per coherent unit of work** — a story should be implementable by one engineer in 1-5 days
2. **Stories are user-perspective** — "As a {user persona}, I want to {action} so that {outcome}"
3. **Each story traces to specific UC-xxx IDs** from the product spec
4. **Stories for [API_TBD] endpoints** must clearly note these are new APIs to be designed
5. **Frontend stories are separate from backend stories** — even if they implement the same use case
6. **Config/feature-flag stories** capture all flags mentioned in the spec
7. **If a system has too much work for one story (>5 days), split it** into multiple stories with clear boundaries

**Acceptance Criteria translation:**

Product spec acceptance criteria are user-facing:
> Given a logged-in user is on the checkout page and has items in cart, When the user clicks "Place Order", Then the order is confirmed and a confirmation email is sent.

This skill translates them into system-level criteria while keeping the user perspective:

For order-service:
> **AC-001:** Given a valid order payload is received via `POST /orders/v1/create` with authenticated user context, When the order is processed, Then (1) an order record is persisted with status "confirmed", (2) inventory is decremented via the inventory-service, (3) an `order.confirmed` event is published to the message queue, (4) the response includes orderId, status, and estimatedDelivery.

For notification-service:
> **AC-001:** Given an `order.confirmed` event is received from the message queue, When the event is processed, Then (1) a confirmation email is sent to the user's registered email within 30 seconds, (2) the email contains orderId, item summary, and delivery estimate, (3) if email delivery fails, the event is retried up to 3 times with exponential backoff.

For Frontend App:
> **AC-001:** Given the user has clicked "Place Order" and the `POST /orders/v1/create` API returns success, When the confirmation response is received, Then (1) a success screen is displayed within 1 second, (2) the screen shows order ID, item summary, and estimated delivery, (3) a "Continue Shopping" button is visible and functional.

### Phase 6: Derive NFRs Per Story

For each story, derive Non-Functional Requirements from these sources:

| Source | NFR Types | Example |
|--------|-----------|---------|
| Product spec UX Requirements | Performance thresholds | Page load < 2s, API response < 500ms p95 |
| Product Constitution / Principles | Reliability, safety, privacy | Data privacy is top priority; no PII in logs |
| Service-specific standards | Service SLAs | Payment service: 99.99% availability |
| Platform constraints (`product-platforms.md`) | Platform-specific limits | Mobile: offline support, low bandwidth |
| Counter metrics from spec | Regression guards | Error rate must not increase > 0.1% |

**Standard NFR categories to evaluate for every story:**

| Category | What to Specify |
|----------|----------------|
| **Performance** | Response time, throughput, concurrency targets |
| **Reliability** | Availability, failover, retry strategy, idempotency |
| **Scalability** | Expected load, growth projections, rate limiting |
| **Security** | Authentication, authorisation, data encryption, input validation |
| **Data Privacy** | PII handling, consent, applicable regulatory compliance |
| **Observability** | Logging, monitoring, alerting, analytics events |
| **Accessibility** | WCAG level, screen reader support, keyboard navigation (frontend stories only) |

Only include NFR categories that are relevant to the specific story. Do not pad stories with generic NFRs.

### Phase 7: Generate Output and Commit

1. Produce `spec-impacted-systems-analysis.md` using the Output Template below
2. Save to the feature folder alongside the product spec:
   **Path:** `epics/<epic-folder>/<feature-folder>/spec-impacted-systems-analysis.md`
3. Commit message: `docs: add spec analysis with system user stories for <feature-code>`
4. If commit fails, share the report directly with the user and suggest manual save

**Present to user:**
- Summary of systems impacted and total stories generated
- Highlight any [API_TBD] endpoints that need engineering design
- Flag any use cases that could not be mapped to a system
- Suggest implementation order based on dependencies

---

## Output Template

The output file `spec-impacted-systems-analysis.md` follows this structure:

```markdown
# Spec Analysis: {FEAT-xxx} — {Feature Name}

**Feature Code:** {FEAT-xxx}
**Source Spec:** `epics/{epic-folder}/{feature-folder}/product_spec.md`
**Generated:** {date}
**Analyst:** Claude (AI Spec Analyser)

---

## Executive Summary

{3-5 sentences: what this feature does, how many systems it touches, how many user stories
were generated, the overall engineering scope (S/M/L/XL), and any key risks or [API_TBD]
items that need engineering design.}

**Systems Impacted:** {count} of {total discovered}
**Total User Stories:** {count}
**Estimated Overall Scope:** {S / M / L / XL}

---

## Discovered System Architecture

{Auto-generated from Phase 0. Lists all systems discovered from OpenAPI specs plus
non-API systems identified during discovery.}

| # | System | Source | Key Responsibility |
|---|--------|--------|--------------------|
| 1 | {service name} | openapi/{folder}/openapi.yaml | {from info.description} |
| 2 | {service name} | openapi/{folder}/openapi.yaml | {from info.description} |
| ... | Frontend App | User-confirmed | {description} |
| ... | CMS / Admin | User-confirmed | {description} |

---

## Impacted Systems Overview

| # | System | Involvement | Stories | Key Changes |
|---|--------|-------------|---------|-------------|
| 1 | {service} | New Logic | {n} | {brief description} |
| 2 | {service} | Modified Logic | {n} | {brief description} |
| ... | ... | ... | ... | ... |

**Involvement Legend:**
- **New Logic** — New endpoints, new business logic, new data models, new UI components
- **Modified Logic** — Changes to existing endpoints, schemas, or logic
- **Consumed** — Reads existing data/APIs without changes (listed separately below)

---

## System: {service-name}

### System Context

{2-3 sentences: what this service does, derived from its OpenAPI info.description
and/or product-as-is.md.}

**Involvement:** {New Logic / Modified Logic}
**Source:** `openapi/{folder}/openapi.yaml`

### User Stories

#### US-{FEAT}-{SVC}-001: {Story Title}

| Field | Value |
|-------|-------|
| **ID** | US-{FEAT}-{SVC}-001 |
| **Title** | {Descriptive, action-oriented title} |
| **Traces To** | UC-{xxx}, UC-{yyy} from product_spec.md |
| **Priority** | Must Have / Should Have / Nice to Have |
| **Estimated Scope** | S / M / L |

**Description:**
As a {user persona}, I want to {action} so that {outcome aligned with product spec use case}.

**User Journeys:**

{Describe the journey steps relevant to this system, referencing the product spec's
sequence diagrams. Include a system-specific Mermaid diagram showing this service's role.}

```mermaid
sequenceDiagram
    actor User
    participant App as Frontend App
    participant SVC as {Service Name}
    participant DB as Database

    User->>App: {user action}
    App->>SVC: {API call with exact endpoint path}
    SVC->>DB: {data operation}
    DB-->>SVC: {response}
    SVC-->>App: {API response}
    App-->>User: {visible outcome}
```

**Acceptance Criteria:**

> **AC-001:** Given {precondition with specific system state},
> When {trigger — API call, event, or scheduled job},
> Then (1) {verifiable outcome with measurable threshold}, (2) {verifiable outcome}.

> **AC-002:** Given {error/edge condition},
> When {failure scenario},
> Then (1) {fallback behaviour}, (2) {error response with specific HTTP status and error code}.

**API Endpoints:**

| Endpoint | Method | Status | Request Schema | Response Schema | Source | Notes |
|----------|--------|--------|---------------|-----------------|--------|-------|
| {path} | {GET/POST/...} | Existing | {schema name} | {schema name} | openapi/{folder} | — |
| {path} | {method} | [API_TBD] | {proposed schema} | {proposed schema} | — | New — needs design |

**Success Metrics:**

{Subset of product spec metrics that this story directly contributes to.}

| Metric | Story Contribution | Target |
|--------|-------------------|--------|
| {metric name} | {how this story contributes} | {target value} |

**Non-Functional Requirements:**

| Category | Requirement | Source |
|----------|-------------|--------|
| Performance | {specific threshold} | Spec UX Requirements |
| Reliability | {specific requirement} | Product Constitution / Principles |
| Data Privacy | {specific requirement} | Applicable regulations |

**Dependencies:**

| Direction | System | Story ID | What Is Needed |
|-----------|--------|----------|---------------|
| Depends on | {service} | US-{FEAT}-{SVC}-{nnn} | {what this story needs from the dependency} |
| Depended on by | {service} | US-{FEAT}-{SVC}-{nnn} | {what depends on this story} |

---

{Repeat for each User Story in this system}

---

{Repeat "## System: {service-name}" for each impacted system}

---

## Consumed Systems (No Stories Required)

These systems are read from but require no changes:

| System | What Is Consumed | Endpoint Used | Source |
|--------|-----------------|---------------|--------|
| {service} | {data consumed} | {exact endpoint path} | openapi/{folder} |

---

## Cross-System Dependencies

```mermaid
graph LR
    {Story ID} -->|"depends on"| {Story ID}
    {Story ID} -->|"depends on"| {Story ID}
```

---

## Implementation Order

Based on the dependency graph, the recommended implementation sequence is:

| Order | System | Stories | Rationale |
|-------|--------|---------|-----------|
| 1 | {service} | US-{FEAT}-{SVC}-001 | {why this goes first — e.g., foundational data model} |
| 2 | {service} | US-{FEAT}-{SVC}-001, -002 | {rationale} |
| ... | ... | ... | ... |

---

## Story Summary

| Story ID | System | Title | Priority | Scope | Traces To |
|----------|--------|-------|----------|-------|-----------|
| US-{FEAT}-{SVC}-001 | {service} | {title} | Must Have | M | UC-001, UC-002 |
| ... | ... | ... | ... | ... | ... |

**Total Stories:** {count}
**Must Have:** {count} | **Should Have:** {count} | **Nice to Have:** {count}

---

## Traceability Matrix

Every Use Case from the product spec must be accounted for:

| Product Spec UC | UC Title | Systems Involved | Story IDs | Coverage |
|----------------|----------|-----------------|-----------|----------|
| UC-001 | {title} | {service-a}, Frontend App | US-{FEAT}-{SVC}-001, US-{FEAT}-FE-001 | Full |
| UC-002 | {title} | {service-b} | US-{FEAT}-{SVC}-001 | Full |
| ... | ... | ... | ... | ... |

**Coverage Legend:**
- **Full** — All acceptance criteria from this UC are covered by the mapped stories
- **Partial** — Some AC covered; remaining items noted in story dependencies or risks
- **Gap** — UC could not be fully mapped — flagged for PM/engineering review

---

## Open Questions & Risks

| # | Question / Risk | Relates To | Owner | Impact |
|---|----------------|-----------|-------|--------|
| 1 | {open question for engineering or PM} | US-{FEAT}-{SVC}-{nnn} | {PM / Eng Lead} | {what happens if unresolved} |
| ... | ... | ... | ... | ... |

---

## Appendix: OpenAPI Sources Referenced

| Service | OpenAPI File | Endpoints Verified |
|---------|-------------|-------------------|
| {service} | openapi/{folder}/openapi.yaml | {list of endpoints checked} |
```

---

## Quality Checklist

Run through every item before finalising the output. Fix issues — don't just note them.

### Completeness
- [ ] Phase 0 discovery was performed — service table confirmed with user
- [ ] Every Use Case (UC-xxx) from `product_spec.md` is covered by at least one User Story
- [ ] Every impacted system has at least one User Story (systems with "Consumed" involvement correctly have no stories)
- [ ] Every `[API_TBD]` endpoint from the product spec has a corresponding story
- [ ] Every existing API endpoint referenced is verified against OpenAPI YAML files
- [ ] All platform-specific differences noted in the spec are reflected in relevant stories
- [ ] Traceability matrix accounts for every UC-xxx → Story mapping
- [ ] No Use Case has "Gap" coverage without an entry in Open Questions

### Story Quality
- [ ] Each story has a clear ID following the `US-{FEAT}-{SVC}-{NNN}` convention
- [ ] Each story traces to specific UC-xxx IDs from the product spec
- [ ] Each story has Given/When/Then acceptance criteria with system-level detail
- [ ] Each story has an API Endpoints table with exact paths from OpenAPI specs
- [ ] Each story has NFRs derived from the spec and product principles
- [ ] Each story has dependencies listed (upstream and downstream)
- [ ] Each story is scoped to 1-5 days of work (if larger, split)
- [ ] Stories use user-perspective language ("As a {user}, I want to...")
- [ ] Every story has at least one acceptance criterion for the error/failure path

### API Accuracy
- [ ] Endpoint paths match exactly what is in the OpenAPI YAML files — no paraphrased paths
- [ ] HTTP methods match the OpenAPI spec
- [ ] `[API_TBD]` endpoints are clearly flagged and not presented as existing
- [ ] Request/response schema names reference the actual OpenAPI `components/schemas` names
- [ ] Current/latest endpoint versions preferred over deprecated ones

### Architectural Alignment
- [ ] Stories respect the discovered service interaction patterns
- [ ] No story assigns responsibility to the wrong service
- [ ] Cross-service dependencies are bidirectionally documented
- [ ] Implementation order follows the dependency graph
- [ ] Frontend stories are separated from backend stories

### NFR Coverage
- [ ] Performance thresholds from the spec's UX Requirements are propagated to relevant stories
- [ ] Product principles (especially reliability and privacy) are reflected in NFRs
- [ ] Counter metrics from the spec are reflected as NFR constraints
- [ ] Only relevant NFR categories are included per story (no padding)

---

## Writing Style

**User-perspective stories.** "As a {user persona}, I want to {action} so that {outcome}." Even backend stories should connect to the user value.

**System-level acceptance criteria.** While stories are user-perspective, ACs include system-level detail to make them actionable for engineering. Reference exact API paths, HTTP methods, error codes, and data schemas.

**Use exact API paths.** Copy endpoint paths verbatim from OpenAPI YAML files. If the endpoint doesn't exist yet, flag it as `[API_TBD]`.

**Be specific, not vague.** Replace "fast" with "< 200ms p95." Replace "handles errors" with "returns HTTP 409 with error code DEVICE_LIMIT_REACHED."

**Use active voice.** "The service validates the request" not "The request is validated."

**Quantify everything you can.** If you can't quantify, say so: "Target TBD — requires baseline measurement."

**Use tables for structured data.** API endpoints, NFRs, dependencies, and metrics are clearer in tables than in prose.

**Use Mermaid diagrams for system flows.** Each story should have a sequence diagram showing the service's role in the journey.

---

## Common Pitfalls

| Pitfall | What to Do Instead |
|---------|-------------------|
| Skipping Phase 0 discovery | Always scan OpenAPI specs and confirm service table with the user before generating stories |
| Creating stories for "Consumed" systems | Consumed systems need no changes — list them in the Consumed Systems table, not as stories |
| Inventing API endpoint names | Use exact paths from OpenAPI specs. Flag new ones as `[API_TBD]` |
| Paraphrasing API endpoint paths | Copy exact paths from OpenAPI YAML files — do not simplify or rename |
| Writing product-level ACs in system stories | Translate user-facing ACs to system-level: include API paths, error codes, data schemas |
| Creating one giant story per service | Split if scope > 5 days. One story = one coherent unit of work |
| Missing error/failure acceptance criteria | Every story needs at least one AC for the failure path |
| Assigning responsibility to wrong service | Use the dynamic domain-to-service mapping and OpenAPI ownership to determine the correct service |
| Ignoring `impact_analysis.md` when present | If an impact analysis exists, use its Service Impact Matrix as an accelerator |
| Generic NFRs applied to every story | Only include NFR categories relevant to the specific story |
| Missing traceability | Every UC-xxx must appear in the Traceability Matrix with story mappings |
| Forgetting config/feature-flag stories | Almost every feature needs a feature flag — check for config-related stories |
| Forgetting shared libraries | Shared types across services may need a dedicated story |
| Ignoring the dependency graph | Implementation order must follow the dependency chain |
| Assuming a fixed number of services | Always use the discovered service count, not a hardcoded number |
| Using deprecated API versions | Prefer current/latest endpoint versions unless the spec specifically requires deprecated ones |
| Ignoring counter metrics from the spec | Counter metrics should appear as NFR constraints in relevant stories |
| Skipping platform-specific differences | If `product-platforms.md` exists and the spec notes platform differences, carry them into relevant stories |

---

## Error Handling

| Error | Action |
|-------|--------|
| Feature code not found | List available feature codes from all epic folders and ask user to retry |
| `product_spec.md` missing | List files in the matched folder, check for alternative spec filenames |
| `product_spec.md` is a placeholder/template | Inform user the spec has placeholder content and cannot be analysed |
| No OpenAPI specs found in `openapi/` | Ask user to provide service information manually or point to API documentation |
| OpenAPI spec malformed or incomplete | Note in the story: "OpenAPI spec incomplete — endpoint details may need verification" |
| `product-as-is.md` missing | Warn user that current-state cross-referencing will be limited |
| `product-constitution.md` missing | Proceed without principle-based NFRs; derive NFRs from spec only |
| Use Case cannot be mapped to any system | Flag in Open Questions table; ask PM/engineering for guidance |
| `impact_analysis.md` missing | Proceed without accelerator — derive system mapping from scratch |
| Service abbreviation collision | Extend abbreviation until unique (e.g., `NOTIF` instead of `NOT`) |
| Commit/save fails | Share report directly with user and suggest manual save |

---

## Example Session

```
User: /spec-analyse FEAT-012

Claude: Let me start by discovering your system architecture...

Phase 0: Discovering System Architecture
Scanning openapi/ folder... found 6 OpenAPI specs:
  1. order-service (Order Management)
  2. payment-service (Payment Processing)
  3. inventory-service (Inventory & Stock Management)
  4. notification-service (Email, SMS & Push Notifications)
  5. user-service (User Accounts & Authentication)
  6. catalog-service (Product Catalog & Search)

Non-API systems detected:
  7. Frontend App (React SPA — referenced in product-overview.md)
  8. Admin Dashboard (Angular — referenced in product-as-is.md)

Service abbreviations: ORD, PAY, INV, NOTIF, USR, CAT, FE, ADMIN
Please confirm this system list before I proceed. [Y/n]

User: Y

Claude: Found: FEAT-012_express_checkout
Feature: Express Checkout — One-Click Purchase Flow

Reading product_spec.md... 6 Use Cases found
Reading impact_analysis.md... accelerator loaded (4 services mapped)
Cross-referencing OpenAPI specs... 4 services verified
Reading product-as-is.md... current checkout implementation mapped

Spec Analysis Complete!

Systems Impacted: 5 of 8
Total User Stories: 11
Estimated Scope: Large

Story Breakdown:
- order-service: 3 stories (express order creation, order validation, order history update)
- payment-service: 2 stories (saved payment method retrieval, one-click charge)
- inventory-service: 0 stories (consumed — stock check read only)
- notification-service: 1 story (order confirmation email/push)
- user-service: 1 story (saved address + payment method preferences)
- Frontend App: 4 stories (one-click button, confirmation overlay, error states, A/B variant)

[API_TBD] Endpoints: 1 (express checkout composite endpoint)
Open Questions: 2 (payment retry policy, A/B test traffic split)

Report saved to:
epics/EPC-004_checkout/FEAT-012_express_checkout/spec-impacted-systems-analysis.md

Implementation Order: user-service → payment-service → order-service → notification-service → Frontend App
```
