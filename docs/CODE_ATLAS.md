# Omega Core code atlas

**Design checkpoint · 28 December 2026**

Core will decide what each principal may discover, which operations can run and what progress clients may see. Evidence stays with the owning solution. This checkout contains a [specification](../SPEC.md), [phased implementation plan](superpowers/plans/2026-12-20-omega-core.md), [README](../README.md) and review guides. All service paths below are proposed. The current Stack gateway and Identity service are separate implementations in sibling projects.

## System boundaries

Clients receive permission-filtered projections. PostgreSQL retains durable decisions and the event outbox. Kafka transports asynchronous events. Notification preferences affect human delivery while lifecycle events continue independently.

![Proposed architecture from callers through Core, PostgreSQL and Kafka](diagrams/architecture.png)

[Architecture source](diagrams/architecture.mmd)

## Module map

| Planned location | Owns | Boundary to exercise |
| --- | --- | --- |
| `contracts/v1/`, `clients/` | OpenAPI and event schemas, generated clients | Reject unknown majors before dispatch |
| `services/policy/` | Principal mapping, delegation, deprovisioning and resource decisions | Recheck workspace and grants after session changes |
| `services/registry/`, `migrations/` | Approvals, leases, receipts, generations and outbox | Ignore stale unloads after reinstall |
| `services/links/` | Short-lived references bound to the source and caller | Authorize both ends on redemption |
| `services/progress/`, `services/hub/` | Run projections, attempt history, redacted notifications and receipts | Replay without inflating counts or double delivery |
| `services/ingestion/`, `services/retrieval/`, `services/models/` | Versioned sources, authorized context and provenance | Prevent denied data from reaching a model |
| `services/sharing/` | Explicit grants, licensing and revocation | Treat sharing as a separate decision |

![Proposed handlers and shared policy dependency](diagrams/modules.png)

[Module source](diagrams/modules.mmd)

## Review paths

**Register and discover.** Two replicas may register one approved package. Keep one visible installation, reject conflicting event IDs and permit recovery from missed revisions.

![Registration with duplicate and stale branches followed by discovery](diagrams/registry.png)

[Registry sequence source](diagrams/registry.mmd)

**Open a related view.** The destination checks the current principal and source rights again, even when a reference was originally valid.

![Reference issue and redemption with authorization at each step](diagrams/links.png)

[Link sequence source](diagrams/links.mmd)

**Replay a failure.** Commit state before acknowledging the consumer position. If delivery was accepted but its receipt was lost, keep an explicit reconciliation state.

![Failure projection and receipt handling during replay](diagrams/progress.png)

[Progress sequence source](diagrams/progress.mmd)

**Retrieve governed content.** Restrict candidates before retrieval and check permissions again before model use. Store provenance for the source, processing run and model version.

![Retrieval, authorization and model context](diagrams/retrieval.png)

[Retrieval sequence source](diagrams/retrieval.mmd)

## Contributor path

Run `git diff --check` and compare the [proposed routes](ENDPOINTS.md) with the [cross-project contracts](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md). Start with the [developer quickstart](QUICKSTART-DEVELOPER.md), then review [testing](TESTING_PLAN.md), [deployment](DEPLOYMENT.md) and [open decisions](../PROGRESS.md).
