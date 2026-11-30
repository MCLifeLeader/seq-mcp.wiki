## Purpose
Use this checklist to diagnose common startup, query, permission, and container-lifecycle failures.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Startup Fails or the Process Exits

1. Confirm `SEQ_URL` and a non-empty `SEQ_API_KEY` reach the process.
2. Check URL format and optional integer ranges in [Configuration](Configuration).
3. For containers, forward variables explicitly; a GUI client may not inherit the terminal environment.
4. If stdin closes, process exit is expected. Launch with `--rm -i` and no TTY through a stdio MCP client.
5. Direct Node startup does not load `.env` automatically.

## Connection, Authentication, or Permission Errors

1. Call `seq_connection_test`; it reports the health endpoint separately from API access.
2. `401`: confirm the key is active and the URL targets the expected Seq instance.
3. `403`: check the exact method and route in `seq_api_catalog`; grant only the required permission.
4. Health success alone does not prove event-read access. Some overview sections can return unavailable while other sections succeed.
5. A redirect may indicate the wrong URL; configure the final HTTP(S) Seq URL because redirects are rejected.

## Empty or Incomplete Query Results

1. Confirm the UTC time window, filter, signal, and API-key visibility.
2. Starter searches and queries default to one hour; for a specific interval provide both bounds.
3. Reduce a broad query and keep the count at or below 500. Check `RowsTruncated` for query truncation.
4. The event stream observes new arrivals only. Use event search to retrieve historical events.

## Connectivity, Timeout, or Size Errors

Check DNS, protocol, port, TLS, and firewall from the actual runtime. For Docker Desktop to host-local Seq, use `host.docker.internal`; Linux may need a reachable host address or host-gateway mapping. Narrow costly queries before increasing `SEQ_TIMEOUT_MS`. Reduce payload/result size or adjust configured byte limits only within accepted ranges.

## Container Remains After a Session

Inspect the specific container without printing its environment:

```bash
docker inspect --format '{{.State.Status}} OpenStdin={{.Config.OpenStdin}}' <container-id>
```

An open stdin stream or ongoing MCP requests may keep it running. An exited record means automatic removal was not used. See [Container Lifecycle](Container-Lifecycle).

## Developer Validation

From the checkout and pinned Node/npm versions:

```bash
npm ci
npm run check
npm test
```

To check the live Seq API contract, provide credentials in the environment and run `npm run validate:live-contract`; it makes requests to the configured Seq instance. Test and CI evidence at the reviewed source revision is summarized in [Test Inventory](Test-Inventory) and [CI and Validation](CI-and-Validation).

## Prepare an Escalation

Include the source SHA, Node/npm versions, exact tool and sanitized arguments, UTC query interval, relevant status/error code, and whether the failure reproduces outside the container. Do not include API keys or sensitive event payloads.

## Related Pages

[Configuration](Configuration) · [Security](Security) · [Container Lifecycle](Container-Lifecycle) · [Test Inventory](Test-Inventory)
