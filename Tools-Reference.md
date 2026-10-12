# Tools Reference

## Recommended Agent Workflow

1. Call `seq_agent_guide` for workflows, examples, tool selection, and limits.
2. Call `seq_connection_test` when connection or authentication is unknown.
3. Call `seq_starter_overview` to inspect API info, current user, diagnostics status, signals, and workspaces.
4. Prefer starter tools for common reads.
5. Call `seq_api_catalog` before advanced routes; match the exact method and route template.

## Guidance and Starter Tools

| Tool                          | Purpose / important inputs                                                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `seq_agent_guide`             | Agent guidance and examples; no inputs.                                                                                            |
| `seq_connection_test`         | Resolved API/health URLs and connectivity; `includeApiInfo` defaults to `true`.                                                    |
| `seq_starter_help`            | Starter aliases and workflow guidance.                                                                                             |
| `seq_starter_overview`        | Read-focused overview; unavailable sections carry their own error details.                                                         |
| `seq_starter_events_search`   | `filter`, `signal`, UTC bounds, `count` (default 50, max 500), `render` (default false). Expands common `@Level` equality aliases. |
| `seq_starter_event_by_id`     | Required `id`; optional `render`.                                                                                                  |
| `seq_starter_data_query`      | Required `q`; optional `signalId`, UTC bounds, `count` (default 100, max 500), `usePost` (default false).                          |
| `seq_starter_signals_list`    | Shared and personal signals visible to the key.                                                                                    |
| `seq_starter_signal_by_id`    | Required signal `id`.                                                                                                              |
| `seq_starter_dashboards_list` | Shared and personal dashboards visible to the key.                                                                                 |
| `seq_starter_alerts_list`     | Shared and personal alerts visible to the key.                                                                                     |
| `seq_starter_events_stream`   | Bounded polling with `filter`, `signal`, `wait` (0–30 seconds, default 5), and `render`.                                           |

## Catalog and Advanced Tools

- `seq_api_catalog`: filter by `method`, `permission`, or `search`; `includeNotes` defaults to false. Returns the built-in route/verb/permission catalog.
- `seq_api_live_links`: discover routes advertised by the target Seq instance; optional `sourceFilter`. Discovery is capped at 1000 links and can skip inaccessible resource documents.
- `seq_api_request`: required `method` and exact catalog `path`; optional `pathParams`, `query`, `body`, and `contentType`.
- `seq_<verb>_<route>`: generated aliases with the route and method fixed; accept the same optional request maps/body fields. Discover exact names through MCP tool listing.

Generic query values must be strings. Supply placeholder values through `pathParams`; the server URL-encodes them. Do not add a leading slash or substitute an arbitrary URL for a catalog template. Generic and generated tools include mutation and administration routes; review permission demands and operation effects before use.

## Server Lifetime Tools

- `seq_server_ttl`: returns `{ idleTimeoutMs, remainingMs }` without resetting the timer.
- `seq_server_keep_alive`: resets the timer and returns those fields without contacting Seq.

Both take no inputs. Other MCP requests reset the idle timer. See [Container Lifecycle](Container-Lifecycle).

## Examples

These objects illustrate tool names and arguments; submit them through your MCP client's tool-call mechanism. Replace the example UTC interval with the interval you need.

```json
{
  "tool": "seq_starter_events_search",
  "arguments": {
    "filter": "@Level = 'Error'",
    "fromDateUtc": "2026-10-12T16:00:00Z",
    "toDateUtc": "2026-10-12T17:00:00Z",
    "count": 50,
    "render": true
  }
}
```

```json
{
  "tool": "seq_starter_data_query",
  "arguments": {
    "q": "select count(*) as Count from stream",
    "fromDateUtc": "2026-10-12T16:00:00Z",
    "toDateUtc": "2026-10-12T17:00:00Z",
    "count": 100
  }
}
```

```json
{
  "tool": "seq_api_request",
  "arguments": {
    "method": "GET",
    "path": "api/events/{id}",
    "pathParams": { "id": "event-123" },
    "query": { "render": "true" }
  }
}
```

Seq request failures return structured JSON text in MCP content with `isError: true`, including actionable authentication, permission, network, or size-limit details. Binary responses use metadata and base64 payloads. See [Configuration](Configuration) for limits and [Security](Security) for permissions.

Full references: [agent workflows](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/agent-workflows.md) and [route catalog](https://github.com/MCLifeLeader/seq-mcp/blob/main/src/route-catalog.ts).
