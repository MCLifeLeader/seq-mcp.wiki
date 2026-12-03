## Purpose
This page explains credential handling, Seq API-key permissions, request protections, and the effect of enabling mutating routes.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Credentials and Transport

Supply `SEQ_URL` and `SEQ_API_KEY` at runtime. The key is sent in the `X-Seq-ApiKey` header. Use an environment/secret store or an ignored local `.env` loaded by the Compose helper. Direct Node startup does not load `.env` automatically.

Do not commit keys or place them in image layers, client configuration, command-line values, logs, screenshots, or issue comments. Prefer forwarding an existing environment variable (`-e SEQ_API_KEY`) over typing the secret into a command. Rotate exposed keys. Use HTTPS with valid TLS for remote Seq. MCP uses stdio; the server exposes no MCP HTTP listener.

## Least-Privilege Keys and Route Effects

For read-focused workflows, start with a key limited to `Read`. Grant `Ingest`, `Write`, `Project`, `Organization`, or `System` only for a specific workflow after checking the official route and verb. Seq continues to authorize each request.

| Permission | Guidance |
|---|---|
| `Read` | Starter event/query and read routes. |
| `Ingest`, `Write` | Only for routes that perform the requested write or ingestion operation. |
| `Project`, `Organization`, `System` | Elevated project, organization/user, or system administration operations; avoid broad grants. |

Cataloged state-changing routes are **disabled by default**. Set `SEQ_ALLOW_MUTATIONS=true` to enable them; the configured API key must also have the required Seq permission. Read-only POST queries remain available. Check `seq_api_catalog` for method, permission, and enabled status before calling an advanced route. The server is not globally read-only when mutation opt-in is enabled.

## Request Boundaries

Advanced calls require an exact cataloged method and route template. The server validates path parameters, bounds request and response sizes and timeouts, rejects redirects, constrains starter query windows to seven days, and caps starter result counts at 500. Generic calls do not automatically add time or result bounds. Use a deliberate UTC interval and small count for broad queries.

The Docker runtime runs as non-root. Avoid privileged mode, Docker socket mounts, unnecessary port publication, and broad API keys. See [Configuration](Configuration) for all setting defaults and [Tools Reference](Tools-Reference) for tool behavior.

## Related Pages

[Configuration](Configuration) · [Tools Reference](Tools-Reference) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
