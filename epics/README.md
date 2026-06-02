# Epics & Features (Execution Hub)

## Purpose
The `epics/` directory is the execution engine of the Spec-Driven Development (SDD) process. No code is written and no automated development tasks are triggered until the specifications in these folders are complete, reviewed, and merged.

This directory is strictly structured for high parsability by both human engineers and AI-native SDLC tools.

## Hierarchy & Naming Conventions
Folders use your work-tracker IDs as identifiers:

* **Epics:** `EPIC-[ID]_[short-name]/` — a logical grouping of related features.
* **Features:** `FEATURE-[ID]_[short-name]/` — an atomic unit of work, inside an epic.

Every epic and feature folder must contain a `README.md` summarizing its purpose, status, and contents.

## The Feature Lifecycle (The 5 Files)
Every feature folder **must** contain these five files. Do not deviate from these filenames:

1. **`product-research.md`** — The "Why" (user evidence, problem statement, go/no-go).
2. **`product-design.md`** — The "Look" (UX flows, design links).
3. **`business-requirements.md`** — The "What" (goals, metrics, user stories).
4. **`product-spec.md`** — The "How" (technical blueprint, logic, APIs, edge cases).
5. **`prototyping/prototyping-feedback.md`** — The "Validation" (testing notes, iteration log).

## Rules of Engagement
1. **Folder Isolation:** All documentation for a feature lives inside its feature folder.
2. **Definition of Done for SDD:** A feature is "Ready for Engineering" only when all 5 documents exist and `product-spec.md` is approved via pull request.
3. **Markdown Purity:** Use clean, standard Markdown tables and lists so AI coworkers can ingest the spec flawlessly when scaffolding code or writing test cases.

## Worked Example
* **`EPIC-0001_example-epic/`** — Contains `FEATURE-0001_example-feature/`, a fully worked example (a "Continue Watching" rail) so you can see how a complete feature folder reads.
