# Implementation Guide

You've been handed a **template** for running an AI-driven, document-first SDLC. It's a sanitized version of a working product knowledge base, rebuilt around a fictional streaming product called **StreamHub** so every document reads like a real instance. Your job is to swap in your own product.

This guide tells you what to do, in what order.

## What's in here

```
product-structure/
├── README.md                      # Orientation
├── IMPLEMENTATION_GUIDE.md         # You are here
├── core/                           # The guiding documents (the "North Star")
│   ├── product-constitution.md     # ← START HERE. Highest leverage.
│   ├── product-overview.md         # Intended product map
│   ├── product-as-is.md            # Current reality (reverse-engineered)
│   ├── product-strategy.md         # Vision, pillars, OKRs
│   ├── product-platforms.md        # Platforms + technical constraints
│   ├── product-timeline.md         # Release history (Epic → User Stories)
│   └── product-references/         # Legal, accessibility, design, analytics events
├── _templates/                     # Seed files for new epics/features
├── epics/                          # Execution hub (worked example inside)
│   └── EPIC-0001_example-epic/     # A complete, worked feature folder
├── openapi/                        # One annotated example API spec + conventions
├── skills/                         # Reusable AI skills (constitution, spec, analyze)
└── agents/                         # Automation agents (research, sync, timeline, as-is)
```

## The order of work

**1. Write your constitution (`core/product-constitution.md`).**
This is the single highest-leverage document. Everything else derives from it. Use `skills/create-product-constitution/SKILL.md` to guide you. The hardest and most important step is ranking your principles — do not skip it. (~23 things to fill in.)

**2. Capture your current reality (`core/product-as-is.md`).**
Run the `agents/product-as-is-creator/` skill against your codebase, or write it by hand. This must be *true* — a stale as-is doc gives AI agents false confidence.

**3. Map the intended product (`core/product-overview.md`)** and **strategy (`core/product-strategy.md`)**.

**4. Document your constraints (`core/product-platforms.md`)** and **references (`core/product-references/`)** — legal, accessibility, design system, analytics events.

**5. Set up execution (`epics/` + `_templates/`).**
Study the worked example in `EPIC-0001_example-epic/`, then delete it. Use the templates to seed real features. Wire up the `agents/` (feature-folder-sync, epic-folder-organizer, timeline-updater) to your work tracker.

**6. Generate your API specs (`openapi/`).**
Use `openapi/example_service/openapi.yaml` as a structural guide. Generate one spec per service from your own code.

**7. Run a feature end to end.**
Research agent → spec skill (with constitutional alignment check) → analyze-spec skill → build. Compare it to how you worked before.

## Finding everything you need to replace

Every piece of content that was product-specific is marked with a `[FILL: ...]` placeholder describing what goes there. Find them all with:

```
grep -rn "\[FILL" .
```

There are ~214 of them. The densest files (constitution, platforms, references) are also the most important — that's where your product's identity actually lives.

## The one idea to hold onto

The point of all this is not process for its own sake. It's a **shared context layer** so that every participant in your SDLC — human or AI — can make product-correct decisions without re-litigating the same questions. Invest most in the constitution and the as-is document; they do the most work.
