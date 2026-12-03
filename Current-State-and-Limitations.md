## Purpose
This page separates implemented behavior from the service’s explicit boundaries and records the main limitations visible in source at this review.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Implemented Coverage

| Area | Status | Evidence |
|---|---|---|
| MCP stdio server and curated Seq tools | Implemented | `src/index.ts`, `docs/tool-reference.md` |
| Cataloged HTTP routes and generated aliases | Implemented; mutation routes disabled by default | `src/route-catalog.ts`, `src/seq-client.ts`, `src/config.ts` |
| Seq HTTP query and resource access | Implemented | `src/seq-client.ts`, `src/index.ts` |
| Bounded WebSocket capture of new events | Implemented; no history replay | `src/event-stream.ts` |
| Query windows, response shaping, connection checks, client-controlled lifecycle | Implemented | `src/query-window.ts`, `src/query-result.ts`, `src/connection-probe.ts`, `src/index.ts` |
| Docker image, Compose, Toolkit catalog artifacts | Implemented | `Dockerfile`, `compose.mcp.yaml`, `catalog/`, build scripts |
| Unit/component and stdio smoke tests; CI validation | Implemented | `test/`, `.github/workflows/` |

## Boundaries and Limitations

- The server connects to a Seq instance managed separately; it does not install or host Seq.
- It queries existing data and does not receive application OTLP telemetry. OTLP ingestion must be configured separately for the application and Seq.
- The MCP transport is stdio only; there is no hosted HTTP MCP endpoint. A closed stream requires a fresh client connection. The Docker integration check uses an HTTP stub for Seq.
- Advanced calls must match the built-in route catalog. Live links may be unavailable for inaccessible resources or differ by Seq version.
- Generic route calls do not automatically impose a result count or time window. Starter searches/queries have bounded defaults and limits.
- The event stream returns at most 100 newly arriving events per call and does not replay history.
- Seq authorization is still decisive. Enabling server mutations does not grant key permissions.

## Verified Current Baseline

At source commit `8f5f2f6946d80f34efddc62d246ee6708872f3b7`, the package version is `0.4.1`, the pinned runtime is Node `26.13.1`/npm `12.2.3`, and the Docker validation workflow completed successfully. Its `npm test` step reported 60 passing, 0 failing, and 0 skipped tests. See [Test Inventory](Test-Inventory) for method and coverage status.

## Related Pages

[Architecture](Architecture) · [Configuration](Configuration) · [Security](Security) · [Test Inventory](Test-Inventory)
