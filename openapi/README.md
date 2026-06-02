# OpenAPI Specifications

OpenAPI 3.0.3 specifications for your backend services. Each subfolder holds the API contract for one service, ideally generated from that service's codebase. These specs are the reference for product and engineering when understanding API capabilities, request/response formats, and service boundaries.

> **Template note:** Only one **annotated example service** is included here. You will generate the rest from your own services — they will differ per service, so this folder ships the *convention*, not a full set. Use `example_service/openapi.yaml` as a structural guide.

## Conventions

Each `openapi.yaml` should follow the same shape the example demonstrates:

1. **A "Known limitations" comment block at the top** — documents gaps in the generated spec (endpoints without examples, omitted sensitive flows, data stores that back certain operations). This is honesty-up-front for anyone reading the spec.
2. **A rich `info.description`** that states: what the service owns, who sees what (platform/role variation), version behavior if multiple API versions run side-by-side, and a set of **User Journey / call-flow tables** mapping steps to endpoints. This is what lets an AI agent reason about the service without reading code.
3. **Tags** grouping endpoints by version and concern.
4. **Standard paths / components** for the actual contract.

## Services

| Folder | Service | Description |
|--------|---------|-------------|
| `example_service/` | Example (Watch History) | Annotated reference showing the expected structure |
| `[FILL]` | `[FILL]` | `[FILL]` |

## Notes
- Keep infrastructure details generic if this repo is shared externally (say "document store" rather than naming a specific database).
- Each spec's "Known limitations" block should be kept current as the service evolves.
