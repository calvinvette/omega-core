# Core deployment design

The repository contains no runnable Core image, infrastructure definition, installation target or production environment. Deploying the sibling Stack provides infrastructure and a trial gateway. Installing Identity provides an upstream issuer. Neither action deploys the proposed Core service.

## Dependencies to provision for integration

| Dependency | Responsibility | Preflight |
| --- | --- | --- |
| Configured identity provider | Authentication and durable subject | Validate issuer, audience and workspace mapping with a synthetic user |
| PostgreSQL | Leases, revisions, projections, receipts, decisions and outbox | Back up state and prove migration and replay behavior |
| Kafka | Lifecycle, progress and issue transport | Test duplicate delivery and outages before enabling external adapters |
| Observability services | Redacted traces and low-cardinality metrics | Verify collector loss leaves run results unchanged |
| Model and retrieval services | Versioned models and scoped retrieval | Test revocation before indexing sensitive inputs |

Keep secrets outside the checkout. Publish only intended TLS endpoints and keep internal service addresses private. Restrict operator views and use recording adapters for notifications during test runs.

Before a release, record the schema revision, compatible client versions, container digest and recovery procedure. Preserve prior approvals and durable receipts. Validate downgrade compatibility before restoring an older image and replay from a known durable consumer position. The [plan](superpowers/plans/2026-12-20-omega-core.md) reserves deployment and merge for human review.
