# Omega Core Implementation Plan

> Use Superpowers executing-plans or subagent-driven-development. Work through the checkboxes in order. A human merges and deploys.

**Goal** · Supply one tested authorization, lifecycle and progress contract for both solutions and all clients.

**Architecture** · Core validates the caller and package before writing a transaction and outbox entry. The Hub publishes events to Kafka. Consumers update replayable PostgreSQL projections. Clients receive permission-filtered views.

**Tech stack** · PostgreSQL, Kafka, OpenTelemetry, Prometheus, Grafana and OpenAPI. Use the stack profile for integration. Service runtime selection is open.

**Spec** · [Core](../../../SPEC.md) and [v1 contracts](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md).

## Global constraints

One organization per installation. Verify workspace and resource on every request. Only approved digests may activate. Human delivery preferences cannot suppress lifecycle changes. Paths and test commands describe proposed deliverables.

## Review focus

Reject conflicting event IDs, delayed unload after reinstall, cross-workspace link replay, duplicate delivery following a crash, and mistaken completion after a partial search.

## 1. Identity and contracts · CORE-1, CORE-6

- [ ] Create `contracts/v1/openapi.yaml`, `contracts/v1/lifecycle.schema.json` and `contracts/v1/progress.schema.json` with the parent examples. Add negative fixtures for a missing workspace, an unknown major and unexpected sensitive payloads. Expose `make test-contracts`. Verify rejection before accepting the valid pair.
- [ ] Add `tests/policy/decisions.json` with bootstrap by subject and group, delegated escalation, denied export, saved view and revoked session cases. Implement the proposed `authorize(principal, workspaceId, action, resourceRef) -> decision` interface in `services/policy/`. Default to denial and record a safe reason code. Test API and proxy parity.
- [ ] Implement upstream mappings and SCIM deprovisioning, verified account linking, discoverability and optional profile sync. Test an email collision, revoked group and repeated bootstrap. Require reauthentication for linking. Commit the policy and schema fixtures with their tests.

## 2. Registry, links and operations · CORE-2, CORE-3

- [ ] In `tests/registry/`, reproduce a two-replica load, duplicate receipt, crashed lease and stale unload from generation 2 after generation 3 is active. Use a fake clock. Implement `services/registry/` and `migrations/001_registry.sql` with approval, activation lease, monotonic sequence, deduplication and outbox records. A conflicting payload with the same ID fails.
- [ ] Implement `POST /v1/registrations` and `GET /v1/workspaces/{workspaceId}/solutions`. Publish change revisions and an authorized resync path. Deny a revoked digest even during broker outage. Add authorized status, start, stop, restart and safe log stream operations with idempotency keys and receipts for the CLI.
- [ ] Add `services/links/` and `tests/links/`. Resolve both registered action names. Bind each short-lived reference to the initiating user, source, workspace and target. Reject a changed user, expired link, absent peer, unmapped participant or revoked permission without an identifying preview. Verify output contains references only. Commit after both clients pass the same fixtures.

## 3. Progress and Hub · CORE-4

- [ ] Add `tests/progress/r1.json` and `migrations/002_progress.sql`. Project unique documents separately from search membership. Preserve each attempt and source. Require the parent R1 totals after shuffled delivery and replay. Missing transitions stay pending reconciliation.
- [ ] Implement `services/progress/` run and error queries and `services/hub/` retries. Commit consumer offsets after durable writes. Simulate a crash after provider acceptance and before acknowledgement. Use provider idempotency where available and mark uncertain deliveries for reconciliation. Exercise email, Teams, Slack, Telegram and Discord with recording adapters. Compare OpenClaw plugin compatibility before reuse.
- [ ] Propagate trace context through a worker retry. Test redaction in errors, low-cardinality Prometheus metrics, operator-only Grafana panels and an unavailable collector. `make test-integration` must show one current failure before retry and zero afterward while history remains queryable.

## 4. Governed data and publication · CORE-5, CORE-6

- [ ] Add `services/ingestion/` and `tests/ingestion/` with file and table fixtures. Route one event to multiple idempotent medallion jobs. Retain source, transformation, embedding and model versions. Test partial inputs, replay, denied content and removal from retrieval results.
- [ ] Add `services/retrieval/` and `services/models/`. Test pgvector and Neo4j retrieval with different document and table chunking, default embedding and explicit alternate version. Record training inputs and MLflow artifacts. Verify model rollback, authorization at retrieval and expiry of generated answers.
- [ ] Add `clients/` generators for Java, Python, TypeScript, Rust and Go with command-line support. Diff the REST schema, require version parity, compile each client and run one shared smoke test per language. Validate the intended MCP2 interface before shipping the Python wrapper. Hold publication on any failed client.
- [ ] Add `services/sharing/` entitlement and license tests for granting, revoking, expiry and paid use without an active grant. Require explicit commercial terms and test billing in a fake ledger. Publish only after human review of compatibility, client artifacts and rollback instructions.
