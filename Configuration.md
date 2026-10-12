# Configuration

## Environment Variables

| Variable                 | Default   | Accepted values / purpose                                                    |
| ------------------------ | --------- | ---------------------------------------------------------------------------- |
| `SEQ_URL`                | Required  | Seq host URL or API base URL. Prefer HTTPS for remote instances.             |
| `SEQ_API_KEY`            | Required  | Nonempty Seq API key, sent in `X-Seq-ApiKey`.                                |
| `MCP_IDLE_TIMEOUT_MS`    | `900000`  | Integer `1–2147483647`; milliseconds without an MCP request before shutdown. |
| `SEQ_TIMEOUT_MS`         | `30000`   | Integer `1000–120000`; timeout per outbound Seq request, in milliseconds.    |
| `SEQ_MAX_REQUEST_BYTES`  | `262144`  | Integer `128–1048576`; maximum outbound request body bytes.                  |
| `SEQ_MAX_RESPONSE_BYTES` | `1048576` | Integer `128–8388608`; maximum inbound response bytes.                       |

Invalid configuration fails startup. Use plain integer strings for numeric settings. See [Container Lifecycle](Container-Lifecycle) for timer behavior.

`SEQ_URL=https://seq.example.com` and `SEQ_URL=https://seq.example.com/api` resolve to the same API base. For these forms, `seq_connection_test` probes `https://seq.example.com/health`, not `/api/health`, and by default also reads the API root. Public health success alone does not establish permission to read events.

## Container Networking

- Docker Desktop: use `host.docker.internal` to reach Seq running on the host.
- Linux Docker Engine: use a reachable host address, or add `--add-host=host.docker.internal:host-gateway` when supported by your Docker installation.
- Seq on a shared container network: use the Seq service name and its internal listening port.
- Remote Seq: use its reachable HTTPS hostname and port.

Inside a container, `localhost` refers to that container. No MCP listening port needs publishing; transport is stdio. This project does not deploy Seq itself.

## Passing Optional Settings

For direct Docker runs, explicitly forward each optional variable you set:

```bash
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY -e MCP_IDLE_TIMEOUT_MS -e SEQ_TIMEOUT_MS -e SEQ_MAX_REQUEST_BYTES -e SEQ_MAX_RESPONSE_BYTES mcp/seq-otlp
```

The checked-in `compose.mcp.yaml` forwards `SEQ_URL`, `SEQ_API_KEY`, and `MCP_IDLE_TIMEOUT_MS`. To apply the three optional `SEQ_*` limits through Compose, add them to the service environment in a local override; simply adding them to `.env` does not forward them into the container.

The catalog maps `seq_url` to `SEQ_URL`, `idle_timeout_ms` to `MCP_IDLE_TIMEOUT_MS`, and the `seq-otlp.seq_api_key` secret to `SEQ_API_KEY`.

## Query Limits

Starter event searches default to 50 events; data queries default to 100 rows/events. Both accept counts `1–500`. UTC time bounds are optional, so provide them explicitly for broad searches; no automatic time window is inserted.

Generic and generated API tools allow up to 25 query entries and 10 path parameters. Map keys are at most 100 characters, values at most 2048 characters, and resolved paths at most 4096 characters. Generic route templates are at most 256 characters and must match the built-in catalog. These bounds do not automatically impose a result count or time window on generic calls.

Implementation references: [configuration](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/config.ts), [idle timer](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/idle-lifetime.ts), and [tool contracts](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/index.ts).
