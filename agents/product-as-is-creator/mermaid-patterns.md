# Mermaid Sequence Diagram Patterns

How to generate user journey sequence diagrams from code analysis. The diagrams use product language — descriptive role names, user-facing actions, and observable outcomes. API endpoint names in arrows are the only technical detail allowed.

> **Note on examples:** The diagrams below use abstract placeholder participants (`Screen A`, `Service`, `Backend`, etc.) so the patterns stay domain-neutral. When you generate diagrams for your own product, replace these with descriptive role names from your actual product (e.g. the screen's user-facing name, the service's capability name).

---

## 1. Diagram Conventions

### Actor and Participant Naming

**Use descriptive roles, not code class names.**

```mermaid
sequenceDiagram
    actor User                              %% Always first — the human
    participant ScreenA as Screen A          %% Descriptive role, named after what the user sees
    participant ScreenB as Screen B          %% Another product surface
    participant Service as Service           %% System role / capability
    participant API as Backend API           %% External API with a domain label
```

**Naming rules:**

| Do (descriptive role) | Don't (code class name) |
|----|-------|
| `Screen A` (named after what it shows) | `HomeActivity`, `MainViewController`, `MainViewModel` |
| `Screen B` | `ListFragment`, `ListVC`, `GridView` |
| `Auth Service` | `LoginBottomSheet`, `AuthManager`, `LoginVM` |
| `Backend API` | `ApiManager`, `AcmeApiManager`, `NetworkService` |
| `Search` | `SearchViewModel`, `SearchPage`, `SearchVC` |
| `Settings` | `SettingsFragment`, `PreferencesVC` |

### Arrow Conventions

```mermaid
sequenceDiagram
    User->>ScreenA: Tap primary action          %% User action — describe the gesture
    ScreenA->>API: GET /resource/{id}             %% API call — include endpoint name
    API-->>ScreenA: Resource details              %% Response — describe what comes back
    ScreenA->>ScreenB: Open next screen           %% System action — describe what happens
    ScreenB-->>User: Result shown                 %% User sees — describe what's visible
```

**Rules:**
- `->>` for actions and requests
- `-->>` for responses and results
- User actions describe gestures: "Tap", "Swipe", "Type", "Scroll", "Long press", "Open app"
- API calls include HTTP method + endpoint path — this is the one allowed technical detail
- Responses describe the outcome in plain language, not the data shape
- UI outcomes describe what the user sees: "Show error toast", "Navigate to next screen", "Display results"

**What goes in arrow labels:**

| Arrow type | Good label | Bad label |
|------------|------------|-----------|
| User → Screen | "Tap primary button" | "onClick(itemId)" |
| Screen → API | "GET /session" | "fetchSessionConfig()" |
| API → Screen | "Session config loaded" | "{tabs: [], features: {}}" |
| Screen → Screen | "Navigate to next screen" | "pushViewController(NextVC)" |
| Screen → User | "Show loading spinner" | "setState({isLoading: true})" |

### Branching

```mermaid
sequenceDiagram
    alt Logged-in user
        App->>API: GET /home (with auth token)
        API-->>App: Personalized content
        App-->>User: Show personalized state
    else Guest user
        App->>API: GET /home (guest token)
        API-->>App: Generic content
        App-->>User: Show generic state with login prompt
    end
```

**Rules:**
- Use `alt`/`else` for branching — not `opt`
- Label branches from the user's perspective: "Logged-in user" / "Guest user", not "authToken != null"
- Include at least one alternate path per journey (error, auth gate, empty state)
- Common branch patterns: success/error, logged-in/guest, entitled/not-entitled, online/offline, first-time/returning

### Notes — Use Sparingly

```mermaid
sequenceDiagram
    Note over App,API: Session must be established<br/>before any data loads
    Note right of ScreenB: State persists<br/>while navigating back
```

**Rules:**
- Notes provide context about preconditions, constraints, or non-obvious behavior
- Do not use notes for code-level details (no analytics events, no cache writes, no state management internals)
- Use `<br/>` for line breaks inside notes
- Maximum 2-3 notes per diagram

---

## 2. Journey Extraction Method

### How to trace a journey from code

**Step 1: Identify the trigger.**
What starts this journey? A user tap, app launch, a push notification, a deep link? Find the UI entry point in the code.

**Step 2: Follow the user's path.**
From the trigger, trace what happens from the user's perspective:
- What does the user see? (loading → content → interaction)
- What does the user do next? (tap, scroll, type)
- What changes on screen? (navigation, new data, error)
- Where does the flow end? (action complete, form submitted, error shown)

**Step 3: Identify system actors.**
Each meaningful system boundary becomes a participant:

| What you find in code | Participant name to use |
|-----------------------|------------------------|
| View/Screen/Page layer | Name the screen after what the user sees |
| ViewModel/Controller/Presenter | Collapse into the screen — don't give it its own lane |
| Service/Repository layer | Name the capability (e.g. `Auth Service`) |
| API client/network layer | Collapse into the API participant |
| External API server | Name the domain (e.g. `Backend API`, `Payment Gateway`) |
| Local storage/persistence | Only include if it affects what the user sees (e.g. offline mode) |

**Key rule: Collapse internal layers.** A typical code flow goes View → ViewModel → Repository → API Client → Server. In the diagram, this becomes: Screen → API. The ViewModel, Repository, and API Client are implementation details — the user doesn't experience them as separate steps.

Only add intermediate participants when they represent a distinct user-visible boundary (e.g. a separate auth service that shows its own UI, or a payment gateway with its own screen).

**Step 4: Map branching.**
For each API call or decision point in the code, check:
- What happens on success?
- What happens on failure?
- Are there auth gates? Entitlement gates? Feature flags?
- What does the user see in each case?

**Step 5: Write the diagram.**
Start with the happy path, then add `alt`/`else` blocks for errors and alternate paths.

---

## 3. Standard Journey Templates

Starting-point templates. The participants are abstract placeholders — rename them after your real product surfaces. Adapt to what the code actually does — omit steps the code doesn't implement, add steps it does.

### App Launch

```mermaid
sequenceDiagram
    actor User
    participant App as App
    participant API as Session API
    participant ScreenA as Landing Screen

    User->>App: Open app
    App->>API: POST /session
    API-->>App: Session configuration

    alt First-time user
        App-->>User: Show onboarding
        User->>App: Complete onboarding
        App->>ScreenA: Navigate to landing
    else Returning user
        App->>ScreenA: Navigate to landing
    end

    ScreenA->>API: GET /landing content
    API-->>ScreenA: Content
    ScreenA-->>User: Display landing screen
```

### Authentication (Verification Code)

```mermaid
sequenceDiagram
    actor User
    participant ScreenA as Login Screen
    participant Auth as Auth Service

    User->>ScreenA: Enter identifier
    User->>ScreenA: Tap "Get Code"
    ScreenA->>Auth: POST /auth/code/send
    Auth-->>ScreenA: Code sent

    ScreenA-->>User: Show code input

    alt Auto-read from SMS
        ScreenA-->>User: Code auto-filled
    else Manual entry
        User->>ScreenA: Type code
    end

    User->>ScreenA: Tap Submit
    ScreenA->>Auth: POST /auth/code/verify

    alt Valid code
        Auth-->>ScreenA: Login successful
        ScreenA-->>User: Navigate to landing
    else Invalid code
        Auth-->>ScreenA: Error
        ScreenA-->>User: Show error, allow retry
    end
```

### Resource Access (with gating)

```mermaid
sequenceDiagram
    actor User
    participant ScreenA as List Screen
    participant API as Backend API
    participant ScreenB as Detail Screen

    User->>ScreenA: Tap item
    ScreenA->>API: GET /resource/access/{id}

    alt Access allowed
        API-->>ScreenA: Resource available
        ScreenA->>ScreenB: Open detail
        ScreenB-->>User: Resource shown
    else Entitlement required
        API-->>ScreenA: Access gate
        ScreenA-->>User: Show upgrade prompt
    else Restricted
        API-->>ScreenA: Restriction
        ScreenA-->>User: Show unavailable message
    end
```

### Search

```mermaid
sequenceDiagram
    actor User
    participant ScreenA as Search
    participant API as Search API

    User->>ScreenA: Tap search icon
    ScreenA-->>User: Show search input

    User->>ScreenA: Type query
    ScreenA->>API: GET /search/suggest?q={text}
    API-->>ScreenA: Suggestions
    ScreenA-->>User: Show autocomplete dropdown

    User->>ScreenA: Select suggestion or submit
    ScreenA->>API: GET /search?q={query}
    API-->>ScreenA: Grouped results
    ScreenA-->>User: Display results by category

    User->>ScreenA: Tap a result
    ScreenA-->>User: Navigate to detail
```

### Deep Link Entry

```mermaid
sequenceDiagram
    actor User
    participant OS as Device
    participant App as App
    participant API as Backend API
    participant Target as Target Screen

    User->>OS: Tap shared link
    OS->>App: Open with deep link URL
    App->>App: Parse link parameters

    alt App has active session
        App->>API: Fetch resource for link
        API-->>App: Resource data
        App->>Target: Navigate to resource
        Target-->>User: Show requested resource
    else No active session
        App->>API: POST /session
        API-->>App: Session established
        App->>API: Fetch resource for link
        API-->>App: Resource data
        App->>Target: Navigate to resource
        Target-->>User: Show requested resource
    end
```

---

## 4. Quality Checklist

Before presenting diagrams at the hard gate, verify each one:

- [ ] Participants use descriptive role names, not code class names
- [ ] Arrow labels for API calls include the endpoint name
- [ ] Arrow labels for user actions describe gestures ("Tap", "Swipe", "Type")
- [ ] Arrow labels for outcomes describe what the user sees
- [ ] At least one `alt`/`else` block for error or alternate path
- [ ] Diagram starts with a user action
- [ ] Diagram ends with what the user sees
- [ ] No code file paths, class names, or method names appear anywhere
- [ ] No analytics events, cache operations, or state management details in notes
- [ ] Diagram is under 50 lines
- [ ] All `alt` blocks close with `end`
- [ ] Internal code layers (ViewModel, Repository, API Client) are collapsed — not given their own participant lanes

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| Code class names as participants | Use descriptive role names |
| Too many participants (>6) | Collapse internal layers |
| Arrow labels with method names | Describe the action or outcome instead |
| No error paths | Add at least one `alt`/`else` |
| Notes about analytics or caching | Remove — these are implementation details |
| Diagram over 50 lines | Split into sub-journeys |
| Ending with a system action | End with what the user sees |

---

## 5. Splitting Long Journeys

If a journey exceeds ~50 lines, split it. Common split points:

- **Authentication sub-flow** — Extract login/verification into its own journey and reference it
- **Payment sub-flow** — Extract purchase into its own journey
- **Error recovery** — If retry/refresh logic is complex, extract it

Reference pattern:
```mermaid
sequenceDiagram
    Note over App,Auth: Login required —<br/>see UJ-03 (Authentication)
```

---

## 6. Coverage Requirement

Every feature in the approved feature list must appear in at least one journey. After generating all diagrams, create a coverage matrix:

| Feature | Journey |
|---------|---------|
| F01 — [Feature name] | UJ-01 ([Journey name]) |
| F02 — [Feature name] | UJ-04 ([Journey name]) |

If any feature is uncovered, create a journey for it before presenting at the hard gate.
