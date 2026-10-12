# Container Lifecycle

The stdio server automatically shuts down after **15 minutes without an MCP request**. Set `MCP_IDLE_TIMEOUT_MS` to change the interval; accepted values are `1–2147483647` milliseconds.

## Timer Behavior

- The timer starts at server startup.
- MCP requests reset it, including initialization, discovery, ping, and failed tool calls.
- `seq_server_ttl` reports `idleTimeoutMs` and `remainingMs` without resetting it.
- `seq_server_keep_alive` resets it without contacting Seq.
- Protocol notifications and outgoing responses do not reset it.

Expiry closes the MCP transport and exits successfully, even if stdin remains open or a Seq request is outstanding. Outstanding requests may be interrupted. Start a new server/container to reconnect after expiry.

The server also shuts down on stdin EOF and handles `SIGTERM` and `SIGINT` gracefully. Diagnostics go to stderr; stdout is reserved for MCP protocol traffic.

## Container Removal

Launch with stdin attached and automatic removal, with required environment variables already set:

```bash
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

The same flags apply to `podman run` after building the image with Podman. `--rm` removes the stopped container record; the image remains available for new sessions.

For Compose, use the provided helpers or, with required variables available:

```bash
docker compose -f compose.mcp.yaml run --rm -i seq-otlp-mcp
```

Avoid detached `docker compose up -d` and restart policies such as `always` or `unless-stopped`, which can relaunch an expired server.

## Lingering Containers

| State                                  | Explanation / action                                                                                                  |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Running, stdin open                    | The launcher still owns the stream. Wait for idle expiry, close the client session, or stop the specific container.   |
| Running beyond the configured interval | Check whether client pings, discovery, or tool requests keep resetting the timer. TTL queries alone do not extend it. |
| Exited but still listed                | The launcher omitted `--rm`; remove the stopped container when no longer needed.                                      |

Removal belongs to the Docker/MCP host. Image labels and catalog metadata cannot force removal. The container does not mount the Docker socket or delete itself. The Docker MCP Gateway normally supplies `--rm -i --init`; investigate the gateway/session launcher when its per-server cleanup fails.

See [Troubleshooting](Troubleshooting) and the [lifecycle implementation](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/idle-lifetime.ts).
