# Skills

Reusable AI skill definitions for the document-first SDLC. Each skill is a self-contained instruction set an AI tool loads to perform a specialized product task consistently.

## Skill Inventory

- **`create-product-constitution/`** — Guides creation of a product constitution: vision, ranked principles, user rights, content/privacy policies, safeguarding, and AI development guidelines. Start here when setting up a new product in this framework.
- **`create-product-spec/`** — Produces a comprehensive PRD/product spec for a feature, with a constitutional alignment check and testable acceptance criteria. Reads from the `core/` documents as context.
- **`analyze-spec/`** — Decomposes an approved `product-spec.md` into per-system engineering User Stories, cross-referenced against the `openapi/` specs and `product-as-is.md`. Bridges product specs and engineering execution.

## How skills relate to the workflow
1. `create-product-constitution` → sets the foundation (run once per product, amend rarely).
2. `product-research-agent` (in `agents/`) → validates a feature idea.
3. `create-product-spec` → turns validated research into an engineering-ready spec.
4. `analyze-spec` → breaks the spec into per-service work items.

## Note
These skills reference the repo's folder layout (`core/`, `epics/`, `openapi/`). If you change the structure, update the path references inside each `SKILL.md`.
