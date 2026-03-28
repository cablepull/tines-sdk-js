# ADR 0005: REST API Fallback for GraphQL Execution

## Status
Accepted

## Context
Tines restricts the `tines-openapi-derived.yaml` models to mere CRUD configuration updates (Reading, Creating, Syncing). To natively Execute an action inside the IDE, we investigated a 200MB Chrome `HAR` trace. It proved that the Tines HQ engine operates almost exclusively over undocumented, internally-versioned Apollo **Persisted GraphQL Query Hashes** (e.g. `operationId: frontend.v1/a0602157e5cb...`), shielding the actual mutation string.

## Decision
Rather than statically wrapping a brittle, unmaintained list of Base64 GraphQL operation IDs that will inherently break upon the next Tines cloud deployment, we successfully verified legacy REST equivalents.
We implemented a UI `Execute Live Run` mapping that actively falls back to hitting `POST /api/v1/actions/[id]/run` and `POST /api/v1/actions/[id]/dry_run`.

## Consequences
- **Positive:** Future-proofs the Desktop application against volatile GraphQL hash rotations.
- **Positive:** Standardizes Authorization Context Headers natively mirroring standard `api/v1` scaffolding interactions.
- **Negative:** Forgoes deep `hasUpstreamEvents` specific telemetry extraction natively bundled inside adjacent GraphQL property inspection streams.
