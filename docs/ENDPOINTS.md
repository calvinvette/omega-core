# Proposed Core endpoints

Core has no live HTTP server, handler module or published OpenAPI file. These two routes appear in [phase 2](superpowers/plans/2026-12-20-omega-core.md). Field names, error codes and response schemas belong in the planned `contracts/v1/openapi.yaml` before clients depend on them.

| Proposed request | Caller and input | Successful outcome | Failure to cover |
| --- | --- | --- | --- |
| `POST /v1/registrations` | Authorized solution runtime with an approved package digest, generation, event identity and lease information | Durable receipt and current registration state | Revoked approval, stale generation, conflicting replay or incompatible version |
| `GET /v1/workspaces/{workspaceId}/solutions` | Authenticated principal with access to the path workspace | Scoped solution list and revision for resync | Missing workspace or revoked grant must disclose no protected metadata |

`services/registry/` will coordinate both operations with `services/policy/`. The CLI control and safe log flows, link redemption and progress reads also need contracts. The current [Stack gateway](https://github.com/calvinvette/omega-stack) can inform these tests. Avoid hard-coding its trial payloads as a new Core client contract.
