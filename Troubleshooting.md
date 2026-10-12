# Troubleshooting

## Startup Fails or Container Exits Immediately

Confirm `SEQ_URL` and a nonempty `SEQ_API_KEY` reach the process. Check numeric configuration ranges in [Configuration](Configuration), including `MCP_IDLE_TIMEOUT_MS`. For Docker, forward variables explicitly; a GUI client's environment can differ from your terminal.

If stdin reaches EOF, shutdown is expected. Launch with `--rm -i` through a stdio MCP client and omit `-t`. Direct Node startup requires environment variables to be loaded first.

## Server Stops After Inactivity

The default idle lifetime is 900000 ms (15 minutes). Check `seq_server_ttl`, use `seq_server_keep_alive` when continued operation is needed, or adjust `MCP_IDLE_TIMEOUT_MS`. Expiry can interrupt outstanding Seq calls; launch a new server to reconnect. See [Container Lifecycle](Container-Lifecycle).

## Container Remains After a Session

Inspect the specific container without printing its environment or secrets:

```bash
docker inspect --format '{{.State.Status}} OpenStdin={{.Config.OpenStdin}}' <container-id>
```

A running container may still have stdin held open by the launcher or receive periodic MCP pings that reset its timer. An exited container record means the launcher omitted automatic removal. Use `--rm`; avoid restart policies and detached Compose launches. See [Container Lifecycle](Container-Lifecycle) for gateway behavior.

## Authentication and Permission Errors

- `401`: confirm the key is valid and active and `SEQ_URL` targets the intended instance.
- `403`: compare the route/verb with `seq_api_catalog` permission demands and grant only the access required for the intended workflow.
- Unavailable overview sections: inspect individual section errors; partial availability is supported.

`seq_connection_test` checks the resolved health URL and, by default, the API root. Public health success alone does not prove event-read permission.

## Connectivity or Timeout Errors

Check DNS, protocol, port, TLS, and firewall access from the runtime/container. For Docker Desktop and host-local Seq, use `host.docker.internal` rather than `localhost`. Linux Engine may require host-gateway mapping or another reachable host address.

Narrow expensive queries before raising `SEQ_TIMEOUT_MS`. A stream `wait` can be up to 30 seconds, so leave sufficient request timeout for the poll plus response processing.

## Invalid Route or Missing Path Parameter

Use the exact catalog template with no leading slash, such as `api/events/{id}`, and supply `{ "id": "event-123" }` as `pathParams`. Use string values in generic query maps. For `404`, compare live links and catalog routes; the target Seq version may differ from the built-in catalog.

## Oversized Requests or Responses

Reduce the body size, query count, or UTC time range. Increase byte limits only when needed and within accepted ranges. For Compose, ensure optional Seq limits are forwarded through the service environment; `.env` alone does not do this.

## No Data or Missing Resources

Check UTC bounds, filters, signal scope, and the API key's visibility. Use `render: true` when rendered messages are needed. Starter list tools request shared and personal resources. Event search expands common `@Level` equality aliases; generic calls use the supplied expression.

## Developer Validation

From the project checkout with its pinned Node/npm toolchain:

```bash
npm ci
npm run check
npm test
```

To compare the catalog with your Seq instance, load `SEQ_URL` and `SEQ_API_KEY` into the environment, then run:

```bash
npm run validate:live-contract
```

The live checker compares advertised links and probes safe read-only endpoints. Keep credentials and sensitive payloads out of shared diagnostics. See the [maintenance playbook](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/seq-mcp-maintenance.md).
