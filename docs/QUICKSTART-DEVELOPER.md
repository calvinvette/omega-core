# Begin a Core contribution

The design can be reviewed with Git and a Markdown viewer. The service runtime, mock server and generated clients have yet to be selected or built. No local credentials are needed.

```sh
git status --short --branch
git log -1 --oneline
git diff --check
```

1. Read [CORE-1 through CORE-6](../SPEC.md) and [the service map](CODE_ATLAS.md). Compare the [proposed routes](ENDPOINTS.md) with the parent [v1 examples](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md).
2. Walk a caller through one allowed workspace and one denied workspace. Change a grant before redemption. Verify the second decision has enough information to deny safely without exposing the record.
3. Start [phase 1](superpowers/plans/2026-12-20-omega-core.md) with the OpenAPI and event schemas, a valid registration and deliberately invalid fixtures. Define how a repeated ID with different data fails before implementing storage.

If a Stack trial succeeds locally, record it as integration evidence for that gateway. Testing the future Core server requires its own fixtures and versioned APIs. The [testing plan](TESTING_PLAN.md) identifies those gates.
