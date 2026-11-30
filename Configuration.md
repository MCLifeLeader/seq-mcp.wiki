## Purpose
This page lists runtime settings and the limits enforced by the server at the reviewed source revision.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Environment Variables

| Variable | Required / default | Accepted values and behavior |
|---|---|---|
| `SEQ_URL` | Required | HTTP(S) Seq host or API base; no user info, query, or fragment. Host form is normalized to `/api`. Configure the final URL because redirects are rejected. |
| `SEQ_API_KEY` | Required | Non-empty Seq key sent in the `X-Seq-ApiKey` header. |
| `SEQ_ALLOW_MUTATIONS` | `false` | `true` or `false`. Enables cataloged state-changing routes only when explicitly true; Seq permissions still apply. |
| `MCP_IDLE_TIMEOUT_MS` | `900000` (15 min) | Integer `1–2147483647`; idle time without an MCP request. |
| `SEQ_TIMEOUT_MS` | `30000` | Integer `1000–120000`; HTTP request and WebSocket handshake timeout in ms. |
| `SEQ_MAX_REQUEST_BYTES` | `262144` | Integer `128–1048576`; maximum outbound body size. |
| `SEQ_MAX_RESPONSE_BYTES` | `1048576` | Integer `128–8388608`; maximum inbound response size. |

Invalid settings fail startup with a configuration error. `.env.example` is a template, not a secret store. Direct Node startup does not load `.env`; Compose helpers can read an ignored local `.env` file.

## Networking and Transport

- Docker Desktop connecting to host-local Seq: use `host.docker.internal`.
- Linux Engine: use a reachable host address or supported host-gateway mapping.
- Shared container network: use the Seq service name and internal port.
- Remote Seq: use a reachable HTTPS endpoint with valid TLS.

The MCP server uses stdio and requires no published listener port. It connects to an existing Seq instance and does not deploy Seq. See [Getting Started](Getting-Started).

## Query and Route Bounds

Starter event searches and data queries default to the last hour. With one UTC boundary, the other is derived within an hour. Windows must be ordered and cannot exceed seven days. Provide both ISO 8601 UTC bounds when the requested interval matters. Search counts default to 50 and query counts to 100; both accept `1–500`.

Advanced API calls require a route/method in the built-in catalog. Path parameters and query/body sizes are bounded, and request/response byte limits apply. These safeguards do not replace a deliberate time window and result count. See [Tools Reference](Tools-Reference) and [Security](Security).

## Compose Forwarding

`compose.mcp.yaml` forwards all optional settings in this table, including `SEQ_ALLOW_MUTATIONS`, with the defaults shown. The Compose helpers also accept explicit values and `.env`; see the helper scripts and [Getting Started](Getting-Started).

## Implementation Sources

- [Configuration parser](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/config.ts)
- [Query window policy](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/query-window.ts)
- [Request and route policy](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/seq-client.ts)
- [Compose service](https://github.com/MCLifeLeader/seq-mcp/blob/main/compose.mcp.yaml)

## Related Pages

[Getting Started](Getting-Started) · [Tools Reference](Tools-Reference) · [Security](Security) · [Container Lifecycle](Container-Lifecycle)
