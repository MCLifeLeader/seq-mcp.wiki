## Purpose
This page summarizes the agent-facing MCP tools and the safe discovery order. For full schemas and examples, consult the maintained [`docs/tool-reference.md`](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/tool-reference.md).

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Recommended Workflow

1. Call `seq_agent_guide` for current selection rules and limits.
2. Call `seq_connection_test` when target, connectivity, or permissions are uncertain.
3. Call `seq_starter_overview` to inspect visible user, diagnostics, signals, and workspaces.
4. Prefer focused `seq_starter_*` tools for common reads.
5. Search `seq_api_catalog` before an advanced API request; use the exact returned method and route template.

## Tool Families

| Family | Tools and purpose |
|---|---|
| Guidance and connection | `seq_agent_guide`, `seq_starter_help`, `seq_connection_test`, `seq_starter_overview` help select tools and diagnose access. |
| Events | `seq_starter_events_search` searches stored events; `seq_starter_event_by_id` retrieves a known event; `seq_starter_events_stream` captures up to 100 new events over WebSocket and does not backfill history. |
| Queries and saved resources | `seq_starter_data_query`, signal list/by-ID, dashboards list, and alerts list. Results are limited and scoped to key visibility. |
| Advanced HTTP API | `seq_api_catalog` searches the official route catalog with pagination and reports method, permission, and enabled state; `seq_api_live_links` discovers advertised links; `seq_api_request` invokes an exact catalog route. |
| Generated route aliases | `seq_<verb>_<route>` fixes method and route in a tool name. Alias availability depends on route and server configuration. |
| Lifetime | `seq_server_ttl` reads idle time remaining; `seq_server_keep_alive` resets the timer without contacting Seq. |

## Query Behavior

Event search defaults to 50 results and data query to 100; both accept counts up to 500. Time bounds default to the last hour and the maximum interval is seven days. For a specific period pass both `fromDateUtc` and `toDateUtc` as UTC timestamps. `seq_starter_events_stream` observes only events arriving after its WebSocket handshake; use event search for history.

Cataloged mutating routes are disabled by default. Set `SEQ_ALLOW_MUTATIONS=true` to expose them; the Seq API key must also have permission. Read-only POST queries remain available. Generic routes do not automatically impose a time window or result count.

## Example Calls

These are MCP tool-call payloads; submit them using the connected MCP client.

```json
{
  "tool": "seq_starter_events_search",
  "arguments": {
    "filter": "@Level = 'Error'",
    "fromDateUtc": "2026-11-30T12:00:00Z",
    "toDateUtc": "2026-11-30T13:00:00Z",
    "count": 50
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

## Related Pages

[Configuration](Configuration) · [Security](Security) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
