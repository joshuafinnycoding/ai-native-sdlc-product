# Product Structure — AI-Driven SDLC Knowledge Base

This repository is a **template** for running a document-first, AI-native product development process. It is the product knowledge base — governance documents, feature specifications, API service definitions, and AI-assisted development tooling. It does **not** contain application source code.

It is structured so that both human team members and AI agents can read it, reason from it, and produce product-correct work without constant handholding.

> **This is a generic, worked example.** Every document is filled in around a fictional product called **StreamHub** — a live TV + on-demand streaming aggregator — so you can see how a real instance reads. Wherever you see a `[FILL: ...]` marker, that is content that was specific to the original product and must be replaced with your own. Search the repo for `[FILL:` to find everything you need to customize.

## Why This Structure Exists

Most product teams run on tribal knowledge: the vision lives in someone's head, decisions are buried in chat threads, and a new contributor — human or AI — has no grounded context. When you point an AI coding agent at that environment, it makes confident but product-wrong decisions.

The fix is not better prompts. It is better documents. This repo is the shared context layer that makes every participant in your SDLC smarter about your product.

## Repository Structure

- **`core/`** — Foundational product documents: constitution, strategy, overview, timeline, as-is state, and shared references. These define what you are building, why, and under what constraints. This is the "North Star" for everything else.
- **`epics/`** — Feature-level execution hub. Each epic groups related features; each feature folder (identified by its work-item ID) contains research, design, business requirements, spec, and prototyping feedback.
- **`openapi/`** — OpenAPI 3.0.3 specifications for your backend services. One annotated example service is included to show the expected structure and conventions; you generate the rest from your own services.
- **`agents/`** — AI agent definitions that automate product operations — folder syncing, timeline updates, research, and as-is document generation.
- **`skills/`** — Reusable AI skill definitions for product constitution writing, spec writing, and spec analysis.

## How to Use This Repo

1. **Starting a new feature?** Begin in `core/` to understand the product's current state, strategy, and constitutional principles. Then create a new folder under `epics/` following the naming convention and the templates in `_templates/`.
2. **Understanding an API?** Browse `openapi/` for the relevant service's OpenAPI spec.
3. **Running AI-assisted workflows?** Check `agents/` for automation agents and `skills/` for reusable skills.

## Key Documents

- `core/product-constitution.md` — Non-negotiable principles and governance
- `core/product-strategy.md` — Long-term vision, strategic pillars, and OKRs
- `core/product-overview.md` — Detailed domain-by-domain product map
- `core/product-as-is.md` — Current production state, reverse-engineered from the codebase

## Getting Started (Adapting This Template)

1. Replace the **constitution** first. Work through the questions in `skills/create-product-constitution/SKILL.md`. This is the highest-leverage document — everything else derives from it.
2. Fill in the rest of `core/`: overview, strategy, timeline, platforms, references.
3. Set up your `epics/` folder using the `_templates/`, so anyone (human or agent) knows exactly which documents to create and in what order.
4. Generate `openapi/` specs from your own services using the example as a structural guide.
5. Search the repo for `[FILL:` and replace every placeholder.
