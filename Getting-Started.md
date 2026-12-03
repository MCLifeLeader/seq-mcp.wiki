## Purpose
This guide takes a developer from a fresh checkout to a built image or a local MCP process connected to an existing Seq instance.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Requirements

| Requirement | Purpose |
|---|---|
| Datalust Seq instance and API key | Seq is external; use a dedicated key with only the permissions needed. |
| Docker Engine/Desktop, or Node.js `26.13.1` and npm `12.2.3` | Run the container or local Node process. Versions are pinned by `.nvmrc` and `package.json`. |
| MCP client with stdio server support | Starts and communicates with the server through stdin/stdout. |

## Build and Run a Container

```bash
git clone https://github.com/MCLifeLeader/seq-mcp.git
cd seq-mcp
docker build -t mcp/seq-otlp .
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

Set `SEQ_URL` and `SEQ_API_KEY` in the launcher's environment or secret store before running. For a local Seq instance under Docker Desktop, use `http://host.docker.internal:10150`; `localhost` inside the container refers to the container itself. Do not publish an MCP port: transport is stdio. Keep `-i`, omit `-t`, and use `--rm`.

The image is built from a digest-pinned Node.js 26.13.1 Alpine base and runs as the non-root `node` user. See [Configuration](Configuration) and [Container Lifecycle](Container-Lifecycle).

## Run Locally with Node

```bash
npm install --global npm@12.2.3
npm ci
npm run build
npm start
```

Provide the required environment variables before starting. Direct Node startup does not load `.env` automatically. For development, `npm run dev` starts the TypeScript source; `npm run check` type-checks it. `npm test` builds and then runs the Node test suite; current evidence is in [Test Inventory](Test-Inventory).

## Compose Helpers

From the project checkout, with environment values available or stored in an ignored `.env` file:

```powershell
./scripts/run-mcp-compose.ps1 -Build
```

```bash
./scripts/run-mcp-compose.sh --build
```

The helpers resolve explicit arguments before environment values and `.env`, build if the image is unavailable, and use `docker compose run` for the stdio process. For concurrent sessions, let Compose generate container names or choose a unique name per session. Docker rejects a name already in use. To pick up changes from a newer checkout, rebuild the image and start a fresh MCP session. Avoid detached `docker compose up -d` for this workflow.

## Docker MCP Toolkit

The repository includes `catalog/server.yaml`, `catalog/tools.json`, generated `catalog/docker-mcp-toolkit.yaml`, and an icon. Build scripts regenerate the local Toolkit manifest. The current catalog advertises 15 curated tools; the runtime also advertises generated route aliases for routes enabled by its configuration.

To install a local manifest into a Toolkit profile, follow the verified root README steps: place the manifest in Docker Gateway’s trusted catalog directory, then run:

```sh
docker mcp profile server add my-profile --server file://seq-otlp.yaml
docker mcp profile server ls --filter profile=my-profile
```

Configure the Seq URL and secret in the profile, then connect an MCP client to it. Consult the [README Toolkit section](https://github.com/MCLifeLeader/seq-mcp/blob/main/README.md#docker-mcp-catalog-compatibility) for the current file-copy commands and Docker version requirements.

## Verify the Setup

- The process starts only when `SEQ_URL` and `SEQ_API_KEY` are supplied.
- The MCP client can discover `seq_agent_guide` and `seq_connection_test`.
- `seq_connection_test` reports health and API access separately; health success alone does not prove read permission.
- `seq_starter_overview` or another permitted starter tool returns data or a scoped, actionable error.
- The server’s stdout remains MCP protocol traffic; diagnostics go to stderr.

## Related Pages

[Configuration](Configuration) · [Tools Reference](Tools-Reference) · [Security](Security) · [Troubleshooting](Troubleshooting)
