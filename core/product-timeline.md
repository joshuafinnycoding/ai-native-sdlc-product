# Product Timeline

> **Template note:** A release-by-release history of what shipped and when. Each release is an **Epic** (with its work-tracker Epic ID and title); the Release Summary is taken from the Epic's description; the table lists the User Stories linked to that Epic, with their IDs and a one-line summary derived from each story's user journey. Newest release first. This file can be auto-maintained by the `product-timeline-updater` agent in `agents/`.
>
> Replace the example entries below with your own. The `AB#` prefix follows the Azure DevOps work-item linking convention — adjust to your tracker.

---

## [v2.4.0] — 2026-05-12
### Epic: AB#4001 — Personalized Home Rails

**Release Summary**
Introduce AI-assisted personalization on the home surface, reordering content rails based on viewing behavior while respecting the constitution's rule against profiling protected-group users.

| User Story | Azure ID | User Journey Summary |
|------------|----------|----------------------|
| Behavior-based rail ordering | AB#4010 | User's most-watched genres surface higher on the home screen |
| Continue-watching rail | AB#4011 | User sees in-progress titles resumable from the last position |
| Cold-start fallback | AB#4012 | New user with no history sees editorially curated rails |

---

## [v2.3.0] — 2026-04-02
### Epic: AB#3500 — Search Improvements

**Release Summary**
Improve search relevance and add multi-language query support so users can find content in their preferred language.

| User Story | Azure ID | User Journey Summary |
|------------|----------|----------------------|
| Multi-language query handling | AB#3510 | User searches in a regional language and gets correctly matched results |
| Typo tolerance | AB#3511 | User with a misspelled query still reaches the intended content |

---

## [v2.2.0] — 2026-02-18
### Epic: AB#3000 — Network-Agnostic Access (Phase 1)

**Release Summary**
First phase of opening the platform beyond a single network's subscribers — authentication and entitlement changes to support general internet access.

| User Story | Azure ID | User Journey Summary |
|------------|----------|----------------------|
| Generic sign-up flow | AB#3010 | A user on any network can create an account and sign in |
| Entitlement re-mapping | AB#3011 | Free-tier entitlements apply correctly to non-network users |
| Migration messaging | AB#3012 | Existing users see clear messaging about the access change |

---

> *Pattern for new entries: copy a block, set the version + date, paste the Epic ID/title and its description summary, then list linked User Stories with their IDs and a plain one-line journey summary.*
