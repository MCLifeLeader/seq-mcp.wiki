# seq-mcp Wiki

This wiki explains how to build, run, and use the seq-mcp server for AI-agent access to Datalust Seq.

Repository: https://github.com/MCLifeLeader/seq-mcp

## What This MCP Server Does

seq-mcp is a standalone MCP server that exposes controlled tools for querying and inspecting a user-owned Seq instance.

Design goals:

- Clear and explicit tool contracts.
- Input validation and safe defaults.
- Bounded query behavior where possible.
- Structured errors for agent clients.

## Prerequisites

- A running Seq instance you control.
- A Seq API key with the minimum permissions needed for your workflows.
- One of the following runtimes:
	- Node.js LTS (for local process run).
	- Docker (recommended for MCP stdio integrations).

## Required Configuration

The server requires both environment variables:

- SEQ_URL
- SEQ_API_KEY

Accepted SEQ_URL formats:

- Host URL (recommended):
	- http://localhost:10150
	- https://seq.example.com
- Full API URL (also supported):
	- http://localhost:10150/api
	- https://seq.example.com/api

If either variable is missing, container startup fails fast with a clear error.

## Quick Start (Docker)

Build:

```bash
docker build -t mcp/seq-otel:latest .
```

Run:

```bash
docker run --rm -i \
	-e SEQ_URL=http://host.docker.internal:10150 \
	-e SEQ_API_KEY=your-key \
	mcp/seq-otel:latest
```

For remote Seq over TLS:

```bash
docker run --rm -i \
	-e SEQ_URL=https://seq.example.com \
	-e SEQ_API_KEY=your-key \
	mcp/seq-otel:latest
```

## Quick Start (Docker Compose Helper Scripts)

PowerShell:

```powershell
./scripts/run-mcp-compose.ps1 -SeqUrl "http://localhost:10150" -SeqApiKey "<YOUR_SEQ_API_KEY>" -ImageTag latest -Build
```

Bash:

```bash
./scripts/run-mcp-compose.sh --seq-url "http://localhost:10150" --seq-api-key "<YOUR_SEQ_API_KEY>" --image-tag latest --build
```

Behavior notes:

- Value precedence: explicit args -> environment variables -> .env file.
- If .env is missing, scripts create a template .env.
- Image tag precedence: explicit tag -> environment -> .env -> latest.

## Local Run (Node)

```bash
npm install
npm run build
```

PowerShell:

```powershell
$env:SEQ_URL = "http://localhost:10150"
$env:SEQ_API_KEY = "your-key"
node dist/index.js
```

## Available Tool Families

Starter tools (common read workflows):

- seq_connection_test
- seq_starter_help
- seq_starter_overview
- seq_starter_events_search
- seq_starter_event_by_id
- seq_starter_data_query
- seq_starter_signals_list
- seq_starter_signal_by_id
- seq_starter_dashboards_list
- seq_starter_alerts_list
- seq_starter_events_stream

Catalog and broad API access:

- seq_api_catalog
- seq_api_live_links
- seq_api_request
- seq_<verb>_<route> (auto-generated from Seq endpoint catalog)

Scope:

- seq_starter_* focuses on safe, common read paths.
- seq_api_request and seq_<verb>_<route> can invoke broader Seq API operations, including non-GET routes.

## API Key Permissions Guidance

Use least privilege and grant only what the client needs.

References:

- https://docs.datalust.co/docs/api-keys
- https://docs.datalust.co/docs/using-the-http-api
- https://docs.datalust.co/docs/server-http-api

Practical profile suggestions:

- Read-only assistant flows: Read only.
- Administrative/mutation workflows: add only the exact additional permissions required by target routes.

Permission guidance summary:

- Read: required for starter query/retrieval workflows.
- Ingest: usually not required unless calling ingestion routes.
- Write/Project/Organization/System: required only for matching admin or mutation routes.

## Client Integration Example (MCP stdio)

Use this in an MCP client config that supports command-based stdio servers:

```json
{
	"mcpServers": {
		"seq-otel": {
			"type": "stdio",
			"command": "docker",
			"args": [
				"run",
				"--rm",
				"-i",
				"-e",
				"SEQ_URL=http://host.docker.internal:10150",
				"-e",
				"SEQ_API_KEY=<YOUR_SEQ_API_KEY>",
				"mcp/seq-otel:latest"
			]
		}
	}
}
```

## Error Handling and Diagnostics

Tool failures are returned as structured MCP errors instead of crashing the process.

Expected guidance behavior includes:

- 401 Unauthorized: recommends checking SEQ_API_KEY and SEQ_URL.
- 403 Forbidden: indicates permission-denied with route-level hints when available.
- Network/timeout failures: returns connectivity diagnostics.

## Security Best Practices

- Never commit SEQ_API_KEY to source control.
- Prefer HTTPS for non-local Seq deployments.
- Use least-privilege API keys.
- Rotate keys regularly and remove unused keys.

## Maintenance and API Mapping

The repo includes generated/maintained API artifacts and maintenance docs:

- docs/api-map.md
- docs/seq-mcp-maintenance.md

For Docker MCP catalog packaging:

- catalog/server.yaml
- catalog/tools.json
- docs/docker-mcp-registry-submission.md

## Troubleshooting

Container exits immediately:

- Confirm SEQ_URL and SEQ_API_KEY are both set.
- Confirm SEQ_URL points to reachable Seq host from where container runs.

Authentication fails (401):

- Verify key validity and scope in Seq.
- Verify endpoint value in SEQ_URL.

Permission denied (403):

- Add only the specific permission needed for the route/tool being called.
- Validate against seq_api_catalog and Seq HTTP API docs.

No data returned:

- Check selected time range/filter criteria.
- Verify data exists in Seq for the queried signal/filter.

## Project Status

Core standalone MCP server is implemented and container-ready.
