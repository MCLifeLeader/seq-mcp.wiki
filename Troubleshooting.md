# Troubleshooting

Use this page to resolve common startup and runtime issues.

## Container Exits Immediately

Checks:

- Ensure both `SEQ_URL` and `SEQ_API_KEY` are set.
- Ensure `SEQ_URL` is reachable from the runtime host/container.
- Validate `SEQ_URL` format (host or `/api` base URL).

## Authentication Fails (`401 Unauthorized`)

Checks:

- Confirm `SEQ_API_KEY` is valid and active.
- Confirm `SEQ_URL` targets the intended Seq instance.
- Confirm key is being sent via `X-Seq-ApiKey` through configured environment.

## Permission Denied (`403 Forbidden`)

Checks:

- Compare called route/tool with required permissions.
- Add only the minimum permission needed.
- Use `seq_api_catalog` to inspect route and permission hints.

## Connectivity or Timeout Errors

Checks:

- Verify DNS and network path from container/host to Seq.
- Confirm firewall rules allow traffic to Seq.
- Confirm correct protocol (`http` vs `https`) and port.

## No Data Returned

Checks:

- Expand the time range.
- Relax filters/signal constraints.
- Verify events exist in Seq for the selected criteria.

## Local Validation Commands

Build image:

```bash
docker build -t mcp/seq-otel:latest .
```

Run with required variables:

```bash
docker run --rm -i \
  -e SEQ_URL=http://host.docker.internal:10150 \
  -e SEQ_API_KEY=your-key \
  mcp/seq-otel:latest
```

## If Problems Persist

- Re-test with `seq_connection_test` first.
- Confirm permissions against official Seq docs.
- Reproduce with the simplest starter tool before broad API calls.

See also: [Getting Started](Getting-Started), [Tools Reference](Tools-Reference), and [Security](Security).
