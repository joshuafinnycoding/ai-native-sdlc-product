# Agents

AI agent definitions that automate product operations. These run within an AI-native coding tool (e.g., Claude Code) to keep the repository synchronized with your work tracker and to assist with product documentation workflows.

> **Template note:** The three sync agents below were originally wired to a specific Azure DevOps organization. They have been genericized — replace every `[FILL: ...]` with your tracker org, project, repo, and credentials. The `product-researcher` and `product-as-is-creator` agents are tracker-agnostic and ready to use.

## Agent Inventory

- **`epic-folder-organizer.md`** — Keeps the repo folder structure in sync with Epic→Feature relationships defined in your work tracker. Creates and organizes folders when new epics or features appear.
- **`feature-folder-sync.md`** — Syncs tracked features to the repo folder structure, ensuring every feature has a folder seeded with the required document templates.
- **`product-timeline-updater.md`** — Monitors the tracker for completed epics and updates `core/product-timeline.md` with release entries.
- **`product-researcher.md`** — Conducts comprehensive product research for new features: market analysis, competitive benchmarking, user insights, and a go/no-go recommendation.
- **`product-as-is-creator/`** — A multi-file skill that generates `product-as-is.md` by reverse-engineering a code repository. Includes Mermaid patterns, output template, and repo-scan strategy.

## Usage
These agents are invoked by an AI-native development tool. Each `.md` file is the agent's system prompt, configuration, and operational instructions — not a standalone script.

## Security
Never commit credentials. Store any access token in an environment variable (e.g., `TRACKER_PAT`) and reference it from the agent. The agents read the token at runtime; they must stop with an error if it is unset.
