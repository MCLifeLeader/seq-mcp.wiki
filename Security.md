# Security

## Credentials and Transport

Provide `SEQ_URL` and `SEQ_API_KEY` at runtime. The server sends the key in the `X-Seq-ApiKey` header. Use environment variables, a secret manager, or an ignored local `.env` file loaded by the Compose helpers. Direct Node startup does not automatically load `.env`.

Do not commit keys or embed them in image layers, client configuration, command arguments, logs, screenshots, or issue comments. Prefer forwarding existing environment variables with `-e SEQ_API_KEY` to placing the key value in the Docker command. Rotate exposed keys and remove unused keys.

Use HTTPS with valid TLS configuration for remote Seq endpoints. Local HTTP examples assume a trusted development network. MCP transport is stdio; the server exposes no MCP HTTP listener.

## Least-Privilege API Keys

For read-focused starter queries, start with `Read` enabled and `Ingest`, `Write`, `Project`, `Organization`, and `System` disabled. Grant additional permissions only for specific workflows that require them.

| Permission     | Usage guidance                                                       |
| -------------- | -------------------------------------------------------------------- |
| `Read`         | Event retrieval and query workflows.                                 |
| `Ingest`       | Ingestion routes when required by the target endpoint/configuration. |
| `Write`        | Mutation routes that demand it.                                      |
| `Project`      | Project-scoped operations that demand it.                            |
| `Organization` | Organization/user-management operations that demand it.              |
| `System`       | System administration operations that demand it.                     |

Check the exact route and verb with `seq_api_catalog`, then confirm against the target Seq version and [Datalust endpoint table](https://docs.datalust.co/docs/server-http-api). An overview can contain unavailable sections with a restricted key; that alone does not justify broader permissions.

`seq_api_request` and generated aliases expose non-GET routes, including mutations and administration. The server is not globally read-only. Starter tools focus on read workflows; querying data with POST does not by itself mean a mutation. Seq enforces the API key's authorization.

## Request Boundaries

Advanced calls must use cataloged method/template combinations. Path parameters are encoded, maps and body sizes are bounded, and requests and responses have configured limits and timeouts. These protections do not automatically limit a generic query's time range or result count.

Use explicit UTC windows and small counts for searches. Review operation effects before write/admin calls. Keep separate dedicated keys for clients and environments where practical.

The Docker runtime uses a non-root user. Avoid privileged mode, Docker socket mounts, and unnecessary port publication. See [Configuration](Configuration) and [Container Lifecycle](Container-Lifecycle).

Further reading: [Datalust API keys](https://docs.datalust.co/docs/api-keys), [HTTP API usage](https://docs.datalust.co/docs/using-the-http-api), and [project security instructions](https://github.com/MCLifeLeader/seq-mcp/blob/main/.github/instructions/security-and-owasp.instructions.md).
