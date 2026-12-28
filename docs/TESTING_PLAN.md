# Core verification plan

This revision supports documentation review, diagram rendering and `git diff --check`. No runtime test runner or Makefile exists. The [build plan](superpowers/plans/2026-12-20-omega-core.md) proposes `make test-contracts` and `make test-integration`.

| Gate | Fixture or intervention | Pass condition |
| --- | --- | --- |
| Policy | Bootstrap twice, delegate above authority, revoke an upstream group | First binding is stable, escalation fails and cached reads stop working |
| Contract | Missing workspace, unsupported major, sensitive event payload | Reject invalid examples before invoking handlers |
| Registry | Two replicas, repeated event, stale unload and expired heartbeat | One active listing and monotonic revision, no stale removal |
| Links | Replay as another user, change workspace, remove peer | Return no identifying preview |
| Hub | Simulate a crash between provider acceptance and receipt write | Deduplicate by recipient and channel or mark uncertainty for review |
| Progress | Replay shuffled R1 events after restart | Two distinct documents, separate attempt history, failure count returns to zero after retry |
| Retrieval | Revoke a source between search and answer | No denied context or citation reaches the caller |
| Publication | Regenerate all planned clients, revoke a sharing entitlement | Compatible smoke tests pass and access ends independently |

Use a fake clock for leases, recording adapters for human channels and an isolated PostgreSQL and Kafka profile for replay. Compare the same principal's results through API, HostUI and CLI. Keep a failed telemetry collector in the matrix.
