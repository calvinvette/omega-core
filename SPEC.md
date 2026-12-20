---
id: SPEC-omega-core
companions: []
sources: []
---

# Omega Core specification

## Why

An operator needs to install trusted solutions, and an analyst needs consistent answers across them. Core owns identity mapping, policy decisions, installation state, the Notifications Hub, authorized pipeline projections and shared service contracts. It does not own another solution’s evidence.

## Capabilities

| ID | Intent | Success |
|---|---|---|
| CORE-1 | Bootstrap and delegate access within one organization. | First startup binds the configured upstream principal or group once. Roles can be narrowed per workspace and solution. Delegation above the grantor's authority fails. Revocation blocks cached links, exports, logs and API requests. |
| CORE-2 | Load only approved, compatible packages and make their capabilities discoverable. | Operators approve exact digests and permissions. Duplicate loads, lost unloads, two replicas and a stale generation converge on one correct authorized listing. Clients can recover missed events. |
| CORE-3 | Authorize linked views without transferring evidence. | An opaque reference opens the destination only for the issuing principal with current source and target rights. Missing, denied, expired and incompatible targets expose no protected metadata. |
| CORE-4 | Track progress and deliver scoped incidents. | A replay of the reference run preserves source associations and previous attempts, reports two distinct documents, and sends one alert for the failed attempt per recipient and enabled channel. Missing telemetry cannot change the result. |
| CORE-5 | Provide governed data and AI services. | A source can trigger multiple pipelines. An authorized result links to the source revision, processing run and model version. A denied source yields no chunks, embeddings, model context or citations through that user's queries. |
| CORE-6 | Publish compatible interfaces and share assets deliberately. | A changed REST contract generates version-aligned clients, passes compatibility tests and records a release. Sharing a licensed stream or pipeline is independently revocable. No charge or sharing begins without explicit terms. |

## Constraints

Follow the parent’s [v1 contracts](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md). Enforce IAM and workspace checks server-side. Kafka transports asynchronous lifecycle, issue and progress events. PostgreSQL retains current state, revisions, receipts, audit references and deduplication records. Keep operational notifications separate from package activation. Never dispatch case text, identifiers that reveal a party, or credentials through human notification channels.

Support SSO, verified account linking across the named upstream providers, SCIM, opt-in discoverability and field-level synchronization preferences. An email match alone cannot join identities. A conflicting principal or uncertain binding requires an explicit review path.

## Non-goals

No web rendering, evidence duplication, unrestricted plugin execution, multi-organization tenancy or automated financial product launch.

## Success signal

Run the shared scenario twice, with a restart between passes. Compare the scoped registry and run projections, alert counts and negative authorization cases. The same actor must see the same entitled state through the API, web shell and CLI.

## Open details

Confirm upstream identity provider, supported model and embedding versions, MCP2 semantics, retention limits and any payment provider before enabling the corresponding features.
