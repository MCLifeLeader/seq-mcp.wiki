seq-mcp is a standalone stdio MCP server that gives AI agents controlled access to an existing Datalust Seq instance. It queries Seq’s HTTP API for stored events and resources, and can capture new events over Seq’s WebSocket stream; it does not host Seq or ingest OTLP from applications.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Quick Facts

| Item | Current value |
|---|---|
| Repository | [MCLifeLeader/seq-mcp](https://github.com/MCLifeLeader/seq-mcp) |
| Default branch / reviewed source | `main` / `8f5f2f6946d80f34efddc62d246ee6708872f3b7` |
| Package / image / server name | `mcp-seq-otlp` / `mcp/seq-otlp` / `seq-otlp` |
| Package version | `0.4.1` (`package.json`) |
| Runtime | Node.js `26.13.1`; npm `12.2.3` |
| Transport | MCP over stdio. The client keeps the session open with stdin. |
| Configuration | Required: `SEQ_URL`, `SEQ_API_KEY`; mutations disabled by default |
| Authored test definitions | 60 Node `node:test` definitions across 7 files; see [Test Inventory](Test-Inventory) |
| Exact-commit CI | [GitHub Actions run 47015677649](https://github.com/MCLifeLeader/seq-mcp/actions/runs/47015677649): 60 pass, 0 fail, 0 skipped; coverage unavailable |

## Start Here

| If you need to… | Read |
|---|---|
| Build, run, or connect a client | [Getting Started](Getting-Started) |
| Understand components and request flow | [Architecture](Architecture) |
| Configure the Seq endpoint and limits | [Configuration](Configuration) |
| Select and call a tool | [Tools Reference](Tools-Reference) |
| Register with Docker MCP Toolkit | [Getting Started](Getting-Started#docker-mcp-toolkit) |
| Diagnose tests and CI | [Test Inventory](Test-Inventory), [CI and Validation](CI-and-Validation) |
| Inspect source layout | [Repository Structure](Repository-Structure) |
| Review credentials and permissions | [Security](Security) |
| Understand shutdown and container cleanup | [Container Lifecycle](Container-Lifecycle) |
| Resolve an error | [Troubleshooting](Troubleshooting) |
| Refresh this wiki | [Wiki Maintenance](Wiki-Maintenance) |

## Architecture at a Glance

The Node.js MCP process exposes curated tools and generated aliases over stdio. Tool handlers validate bounded inputs, then call the configured Seq API; the event stream handler opens a bounded WebSocket capture. See [Architecture](Architecture) for the component and validation flows.

```mermaid
flowchart LR
    Client[MCP client] <-->|stdio| Server[Node.js MCP server]
    Server --> Config[Validated environment config]
    Server --> Tools[Curated tools and route aliases]
    Tools -->|HTTPS or HTTP with API key| Seq[Existing Seq instance]
    Tools -->|bounded WebSocket capture| Seq
    Tests[node:test suites] -. exercise .-> Server
    CI[GitHub Actions] -. build and validate .-> Server
```

## Fast Start

With Docker installed and the required environment variables available to the process:

```bash
git clone https://github.com/MCLifeLeader/seq-mcp.git
cd seq-mcp
docker build -t mcp/seq-otlp .
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

Keep stdin attached for the stdio session, omit a TTY, and provide the key through a secret store or inherited environment. See [Getting Started](Getting-Started) for Compose and local Node setup.

## Authoritative Sources

Implementation and contracts in `src/`, `package.json`, `.nvmrc`, `Dockerfile`, `compose.mcp.yaml`, `catalog/`, and `.github/workflows/` take precedence over summaries here. The root [README](https://github.com/MCLifeLeader/seq-mcp/blob/main/README.md) and [`docs/`](https://github.com/MCLifeLeader/seq-mcp/tree/main/docs) provide maintained usage references. Test evidence and its counting method are recorded in [Test Inventory](Test-Inventory).

## Related Pages

[Getting Started](Getting-Started) · [Architecture](Architecture) · [Configuration](Configuration) · [Test Inventory](Test-Inventory)
