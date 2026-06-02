---
name: product-as-is-from-code
description: "Generate a product as-is document by reverse-engineering a code repository. The output captures every user-facing feature and a Mermaid sequence diagram user journey for each feature — derived entirely from code, not assumptions. No code file references, no API inventories, no analytics events, no technical debt. The output is a product document, not a technical document. Use this skill whenever the user asks to document an existing product from its codebase, create an as-is document from a repo, reverse-engineer a product from source code, generate product documentation from a codebase, or wants to understand 'what does this codebase actually do'. Also trigger when the user provides a local repo path and asks for product documentation or feature inventory. This skill works with any frontend or backend framework — it detects the stack from the repo itself."
---

# Product As-Is From Code

## Purpose

Reverse-engineer a code repository into a product as-is document. The output is a single Markdown file that captures two things:

1. **Every user-facing feature** the product ships today, organized by functional domain
2. **A Mermaid sequence diagram user journey** for every feature, showing how a user moves through it

The document is derived entirely from code. It contains no code file paths, no code references, no API inventories, no analytics events, no technical debt. It is a product document for product managers, designers, and stakeholders — not an engineering reference.

The only place API names appear is inside Mermaid sequence diagram arrows, where they illustrate what happens during a user flow.

## When to Use This Skill

- Documenting what a product actually does from its codebase
- Creating a feature baseline before new work begins
- Onboarding product stakeholders onto an unfamiliar product
- Building a shared understanding of the current user experience

## Inputs

**Required:**
- A local folder path to a cloned repository

**Optional (improve output quality if available):**
- Product name and brief description (if not inferrable from repo)
- Branch name to document (defaults to current checked-out branch)
- Known platform context (e.g., "this is the iOS app" or "this is the web frontend")

## Output

A single `.md` file: `<product-name>-as-is.md`, saved to `/mnt/user-data/outputs/`.

Before writing any output, read `references/output-template.md` for the exact document structure.

---

## Process Overview

This skill operates in four phases with a hard gate between each. Do not proceed to the next phase without explicit user approval.

| Phase | Focus | Gate |
|-------|-------|------|
| 1. Repo Scan & Product Understanding | Understand the tech stack, product scope, and feature surface | 🔴 Present product summary, get approval |
| 2. Feature Extraction | Exhaustive feature inventory organized by domain | 🔴 Present feature list, get approval |
| 3. User Journey Generation | Mermaid sequence diagram for every feature | 🔴 Present journeys, get approval |
| 4. Assembly & Delivery | Compile all approved parts into the final document | Deliver file |

---

## Phase 1: Repo Scan & Product Understanding

The purpose of this phase is to understand what the product is and what it does — not to catalogue the code. Read `references/repo-scan-strategy.md` for framework detection heuristics.

### Step 1.1: Validate Access

```bash
ls -la <provided-path>
git -C <provided-path> log --oneline -1
git -C <provided-path> branch --show-current
```

### Step 1.2: Repo Census

Determine scale and composition to plan the scan.

```bash
# File count by extension (top 20)
find <repo-path> -type f \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/build/*' \
  -not -path '*/dist/*' \
  -not -path '*/Pods/*' \
  -not -path '*/.gradle/*' \
  -not -path '*/DerivedData/*' \
  -not -path '*/__pycache__/*' \
  -not -path '*/vendor/*' \
  | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20

# Directory structure (2 levels)
find <repo-path> -maxdepth 2 -type d \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/build/*' \
  -not -path '*/dist/*' \
  -not -path '*/Pods/*' \
  | head -60

# Total source file count
find <repo-path> -type f \( -name '*.js' -o -name '*.jsx' -o -name '*.ts' -o -name '*.tsx' -o -name '*.swift' -o -name '*.kt' -o -name '*.java' -o -name '*.py' -o -name '*.dart' -o -name '*.vue' -o -name '*.svelte' -o -name '*.go' -o -name '*.rb' -o -name '*.cs' -o -name '*.cpp' -o -name '*.c' -o -name '*.h' -o -name '*.m' \) \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/build/*' \
  -not -path '*/dist/*' \
  -not -path '*/Pods/*' \
  | wc -l
```

### Step 1.3: Framework & Product Detection

Detect the stack from manifest files and config files. Extract product-level facts:
- Product/app name and version
- Platform (iOS, Android, Web, etc.)
- Core product type (streaming app, e-commerce, SaaS tool, etc.)
- Key capabilities visible from top-level structure (e.g., has a media module, has a search module, has payments)

### Step 1.4: Feature Surface Mapping

Before deep-reading code, build a feature map from structure alone:
- Screen/page names from routes or navigation config
- Module/feature directory names
- UI component directory names (feed, search, list, etc.)

This gives the skeleton that Phase 2 will flesh out.

### 🔴 Hard Gate 1: Product Summary

Present to the user:

1. **Product identity** — name, platform, version, branch
2. **Product type** — what kind of product this is (1-2 sentences)
3. **Tech stack summary** — framework, language, architecture pattern (kept brief — this is context, not the deliverable)
4. **Feature surface preview** — preliminary list of feature areas detected from directory structure and route definitions
5. **Scanning plan** — which areas the next phase will focus on

Ask: *"Here's what I found. Does this look right? Any feature areas I should focus on or skip?"*

Wait for explicit approval.

---

## Phase 2: Feature Extraction

### Step 2.1: Feature Discovery

Features are discovered by examining the code, but the output describes only what the user experiences. Use these discovery vectors:

1. **Screens/pages** — Each distinct screen is likely a feature or sub-feature
2. **Route definitions** — URL routes, navigation stacks, deep link handlers
3. **UI components** — Reusable components reveal feature patterns
4. **Conditional logic** — Feature flags, subscription gates, and auth checks reveal feature boundaries
5. **String resources** — UI strings and localization keys describe what users see

### Step 2.2: Feature Organization

Group features into functional domains. Adapt domain names to the actual product — these are examples:

- Content Discovery & Browsing
- Search
- Playback
- Personalization (favorites, watchlist, continue watching)
- Authentication & Accounts
- Subscriptions & Payments
- Navigation & Layout
- Notifications
- Settings & Preferences
- Sharing & Social
- Accessibility
- Offline / Download

For each feature, capture:

| Column | What to write |
|--------|---------------|
| # | Sequential number (F01, F02...) across all domains |
| Feature | Descriptive name |
| Description | What the user can do, in 1-2 sentences. Written from the user's perspective, not the code's |

**No file paths. No code references. No class names.** The feature table is a product artefact.

### Step 2.3: Scanning Execution for Monorepos

For large repos (2,000+ files), use a tiered approach:

**Tier 1 — Structure scan:** Directory listings, file names, route definitions, manifest files. Build the feature skeleton from naming conventions.

**Tier 2 — Targeted reads:** Read entry points, route configs, navigation files, constants/config files, string resource files. Fill in feature details.

**Tier 3 — Feature-specific deep reads:** For complex features, read the primary implementation files to understand modes, states, and edge cases.

Do not read every file. Read strategically to understand what the user sees and does.

### Step 2.4: Writing Feature Descriptions

**Good:** Describes what the user experiences.
> "Users can search across channels, movies, and shows with real-time autocomplete suggestions as they type."

**Bad:** Describes what the code does.
> "SearchViewModel calls the /search/suggest endpoint with debounced input and maps the response to SearchResult models."

Every description should pass this test: *Would a product manager who has never seen the code understand what this feature is?*

### 🔴 Hard Gate 2: Feature List Review

Present the complete feature list organized by domain. Include:
- Total feature count and domain count
- Any areas where the feature boundary was ambiguous

Ask: *"Here's the feature list I extracted. Any features missing, misnamed, or miscategorized?"*

Wait for explicit approval.

---

## Phase 3: User Journey Generation

Before generating Mermaid diagrams, read `references/mermaid-patterns.md` for conventions and quality standards.

### Step 3.1: Journey Coverage

Generate a Mermaid sequence diagram for **every feature** in the approved feature list. Some features will share a journey when they form a single user flow; smaller features may be grouped.

Grouping rules:
- Features that form a single user flow should share one journey (e.g., "Search input" + "Autocomplete" + "Search results" = one Search journey)
- Standalone features get their own journey (e.g., a self-contained settings flow is its own journey)
- Settings/preferences can be grouped into one journey unless individual settings have complex flows

Every feature from the approved list must appear in at least one journey. If a feature is not covered, the skill has missed it.

### Step 3.2: Journey Extraction from Code

For each journey, trace the user's path through the code:

1. **Start with the user action** — what does the user tap, swipe, type, or see?
2. **Follow the flow** — what happens next from the user's perspective? What does the app show, load, or navigate to?
3. **Map the system actors** — use descriptive role names (not code class names) as participant labels. Examples: `Search`, `Auth Service`, `Landing Screen`, `Detail Screen`
4. **Include API calls in arrows** — API endpoint names are the one technical detail allowed in diagrams. They appear as arrow labels to show what the system does during a flow
5. **Show branching** — success/error paths, logged-in vs. guest, premium vs. free
6. **Show what the user sees** — loading states, error messages, empty states, navigation changes

### Step 3.3: Participant Naming

Participants should be descriptive roles, not code class names:

**Good participants:**
```
participant ScreenA as Landing Screen
participant ScreenB as Detail Screen
participant Auth as Auth Service
participant Sub as Subscription Service
```

**Bad participants:**
```
participant VM as LandingViewModel
participant DVC as DetailViewController
participant LBS as LoginBottomSheet
```

The exception: API endpoint names in arrow labels are fine.
```
Auth->>API: POST /auth/code/verify    ← This is acceptable
```

### Step 3.4: Diagram Quality

Each diagram should:
- Start with a user action
- End with what the user sees
- Include at least one error/alternate path
- Stay under ~50 lines (split if longer)
- Use API names only in arrow labels, nowhere else

### 🔴 Hard Gate 3: User Journey Review

Present all Mermaid diagrams grouped by domain, with a brief prose description before each. Flag any journeys where the flow was ambiguous.

Also present a **coverage matrix** — a table mapping every approved feature to the journey that covers it. Any gaps should be visible.

Ask: *"Here are the user journeys. These are drafts — some flows may need refinement. Which look good? Which need corrections? Are all features covered?"*

Wait for explicit approval.

---

## Phase 4: Assembly & Delivery

### Step 4.1: Assemble the Document

Read `references/output-template.md` and compile all approved content into a single `.md` file.

### Step 4.2: Quality Check

Before delivering, verify:
- [ ] Every feature description is written from the user's perspective, not the code's
- [ ] No code file paths, class names, or code references appear anywhere in the document
- [ ] No analytics events, SDK details, or technical debt items appear
- [ ] API names appear only inside Mermaid diagram arrow labels
- [ ] Every feature from the approved list is covered by at least one user journey
- [ ] All Mermaid diagrams use valid syntax
- [ ] Participant names are descriptive roles, not code class names
- [ ] The document states the branch and date it was generated from

### Step 4.3: Save and Present

```bash
cp /home/claude/<product-name>-as-is.md /mnt/user-data/outputs/<product-name>-as-is.md
```

Present the file using `present_files`.

---

## Key Principles

1. **Code is the source, not the output.** The code is how you discover what the product does. But the document describes the product, not the code. No file paths, no class names, no code snippets.

2. **User perspective only.** Every feature description and journey should be understandable by someone who has never seen a line of code.

3. **API names are the one exception.** Inside Mermaid sequence diagram arrows, API endpoint names are allowed because they show what the system does during a user flow. They appear nowhere else.

4. **Every feature gets a journey.** This is not a document with a feature list and a few sample flows. Every feature maps to a user journey. The coverage matrix at Hard Gate 3 enforces this.

5. **Exhaustive, not interpretive.** Document what the product does today. Do not speculate about intent, strategy, or what should exist.

6. **Draft-quality Mermaid is fine.** Journeys auto-generated from code will be ~70% accurate. Hard gates exist for the user to refine them.