## Purpose
The server is a stdio process whose lifetime is controlled by MCP traffic and its launcher. This page describes idle expiry, signals, and container cleanup.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Timer Behavior

The default idle lifetime is 900000 ms (15 minutes); set `MCP_IDLE_TIMEOUT_MS` to change it. MCP requests reset the timer, including initialize, tool discovery, ping, and failed tool calls. `seq_server_ttl` reports `idleTimeoutMs` and `remainingMs` without resetting it. `seq_server_keep_alive` resets it without calling Seq. Protocol notifications and outgoing responses do not extend the timer.

At expiry the process closes its MCP transport and exits successfully. An outstanding Seq call can be interrupted. The server also shuts down on stdin EOF and handles `SIGTERM` and `SIGINT`; diagnostics go to stderr, and stdout remains MCP protocol traffic.

## Container Launch

Attach stdin, do not allocate a TTY, and request automatic removal:

```bash
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

With Compose:

```bash
docker compose -f compose.mcp.yaml run --rm -i seq-otlp-mcp
```

Use a connected stdio MCP client to own the process. Avoid detached `docker compose up -d` and restart policies that relaunch an expired server. The repository helper scripts use `docker compose run` and are described in [Getting Started](Getting-Started).

## Lingering Containers

| Observed state | Likely explanation / action |
|---|---|
| Running with stdin open | The client or launcher still owns the stream; close the session or stop that specific container. |
| Running beyond the idle interval | Client pings, discovery, or tool calls may keep resetting the timer. TTL queries alone do not. |
| Exited but still listed | The launcher omitted `--rm`; remove the stopped container record when appropriate. |

Removal belongs to the Docker/MCP host. The service does not mount the Docker socket or delete itself. Image labels and catalog metadata do not force cleanup. The Docker MCP Gateway normally launches stdio services with automatic removal; investigate the gateway/session launcher if cleanup fails.

## Related Pages

[Getting Started](Getting-Started) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting)
