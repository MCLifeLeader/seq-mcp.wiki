## Purpose
This page explains how the MCP client keeps the stdio server open, how the server shuts down, and how Docker removes its container.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Session Lifetime

While the client keeps stdin open, the server remains available between requests. Stdin EOF closes the MCP transport, cancels outstanding Seq requests, and shuts down the process. The server also handles `SIGTERM` and `SIGINT` as graceful shutdown requests.

[PR #25](https://github.com/MCLifeLeader/seq-mcp/pull/25) removed the former 15-minute idle shutdown, the `MCP_IDLE_TIMEOUT_MS` setting, and the `seq_server_ttl` and `seq_server_keep_alive` tools. If an older image closed a session after idle, rebuild the image and start a fresh client session to pick up the fix.

## Container Launch

Attach stdin, do not allocate a TTY, and request automatic removal:

```bash
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

With Compose:

```bash
docker compose -f compose.mcp.yaml run --rm -i seq-otlp-mcp
```

Use a connected stdio MCP client to own the process. Avoid detached `docker compose up -d` and restart policies that relaunch the server outside the client session. The repository helper scripts use `docker compose run` and are described in [Getting Started](Getting-Started).

## Lingering Containers

| Observed state | Likely explanation / action |
|---|---|
| Running with stdin open | The client or launcher still owns the stream; close the session or stop that specific container. |
| New session fails with a container name conflict | Let Compose generate a name or choose a unique one. The launchers leave the existing container in place. |
| Exited but still listed | The launcher omitted `--rm`; remove the stopped container record when appropriate. |

Removal belongs to the Docker/MCP host. The service does not mount the Docker socket or delete itself. Image labels and catalog metadata do not force cleanup. The Docker MCP Gateway normally launches stdio services with automatic removal; investigate the gateway/session launcher if cleanup fails.

## Related Pages

[Getting Started](Getting-Started) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting)
