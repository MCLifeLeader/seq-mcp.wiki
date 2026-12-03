## Purpose
This page records the repository components, dependency flow, request paths, and boundaries at the reviewed source commit.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Components and Dependencies

| Component | Location | Responsibility / status |
|---|---|---|
| MCP server | `src/index.ts` | Implemented; registers curated tool schemas and generated route aliases, connects through MCP stdio transport. |
| Configuration and policy | `src/config.ts`, `src/seq-client.ts`, `src/route-catalog.ts` | Implemented; validates environment, catalog routes, enforces request policies and mutation opt-in. |
| Seq HTTP client | `src/seq-client.ts` | Implemented; calls configured Seq API using `X-Seq-ApiKey`, bounds requests/responses and rejects redirects. |
| Event capture | `src/event-stream.ts` | Implemented; opens a bounded Seq WebSocket capture for new arrivals; no historical replay. |
| Query and result helpers | `src/query-window.ts`, `src/query-result.ts`, `src/format.ts` | Implemented; applies time-window and result limits and formats structured output. |
| Lifecycle / connection | `src/index.ts`, `src/connection-probe.ts` | Implemented. Detects client EOF, handles shutdown signals, and checks upstream Seq connectivity. |
| Container and registration | `Dockerfile`, `docker/`, `compose.mcp.yaml`, `catalog/` | Implemented; builds a non-root image and provides Compose and Docker MCP Toolkit artifacts. |
| Tests | `test/*.test.mjs` | Implemented; Node built-in `node:test` suites. |
| CI validation | `.github/workflows/docker-build-validate.yml` | Implemented; test, static checks, image build and container/catalog validation. |

## Request and Data Flow

```mermaid
flowchart LR
    Agent[Agent or MCP client] <-->|MCP stdio| Entry[src/index.ts]
    Entry --> Schema[Zod input schemas]
    Schema --> Policy[Route, time, count, byte and mutation policy]
    Policy --> Http[SeqClient HTTP]
    Policy --> Ws[Event stream WebSocket]
    Http --> Seq[(Existing Seq instance)]
    Ws --> Seq
    Seq -->|JSON / bounded events| Entry
    Entry -->|MCP content or structured error| Agent
```

The client starts the process and exchanges MCP messages over stdin/stdout. An open stdin keeps the session available between requests. Client EOF closes the MCP server and cancels outstanding Seq calls. `src/index.ts` validates tool input and dispatches to helper modules and `SeqClient`; the HTTP client adds the API key header and enforces configured request boundaries. Event capture uses WebSocket and returns only new matching events observed during the bounded wait. Diagnostics are written to stderr so stdout remains protocol traffic.

## Test and Build Flow

```mermaid
flowchart LR
    Source[src and test] --> Npm[npm test]
    Npm --> Build[TypeScript build]
    Build --> NodeTest[node --test]
    Workflow[GitHub Actions workflow] --> Npm
    Workflow --> TypeCheck[npm run check]
    Workflow --> Image[Docker image and startup checks]
    Image --> DockerQuery[Same-session Seq query after idle]
    Workflow --> Catalog[Catalog and Compose checks]
```

The current suite and evidence are listed in [Test Inventory](Test-Inventory). GitHub Actions repeats one lifecycle test against the built image with a local HTTP stub. It reports that execution separately from the main suite.

## Scope Boundaries

This repository implements an MCP adapter to an existing Seq deployment. It does not deploy or host Seq, receive application OTLP telemetry, or expose an HTTP MCP endpoint. OTLP ingestion is a separate Seq/application configuration. Generated API aliases follow the built-in route catalog and runtime settings; Seq API-key authorization remains enforced by Seq.

## Related Pages

[Repository Structure](Repository-Structure) · [Configuration](Configuration) · [Tools Reference](Tools-Reference) · [Test Inventory](Test-Inventory)
