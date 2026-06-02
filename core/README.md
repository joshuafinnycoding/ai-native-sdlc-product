# Core Guiding Documents

## Purpose
The `core/` directory is the "North Star" for the entire product. It contains the global, high-level documents that define what you are building, why, and the boundaries you operate within.

These documents provide the foundational context that human team members, stakeholders, and AI agents need before any specific feature execution begins.

## Directory Contents
Do not add feature-specific information here. This directory is reserved exclusively for system-wide context:

* **`product-constitution.md`** — Core values, ethical guardrails, and non-negotiable principles. Use this to settle tie-breakers.
* **`product-overview.md`** — The detailed domain-by-domain product map covering all capabilities, user types, and platform tiers.
* **`product-as-is.md`** — The **Living Document**: the current production state, reverse-engineered from the codebase. Must always reflect reality.
* **`product-strategy.md`** — The long-term vision, strategic pillars, and OKRs.
* **`product-timeline.md`** — A release-by-release history of what shipped and when (auto-updatable by the timeline-updater agent).
* **`product-platforms.md`** — Supported platforms and their technical constraints.
* **`product-references/`** — Shared reference documents: accessibility standards, design guidelines, analytics event catalog, and legal/regulatory requirements.

## Rules of Engagement
1. **Global Context Only:** If a rule or definition applies only to one feature, it belongs in `epics/`, not here.
2. **The "As-Is" Mandate:** `product-as-is.md` must be updated alongside any production deployment. It must always reflect reality.
3. **Immutability:** Changes to `product-constitution.md` or `product-strategy.md` require high-level stakeholder approval.
