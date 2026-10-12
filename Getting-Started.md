# Getting Started

You need an existing Datalust Seq instance, a dedicated API key, and Docker or the project's pinned Node.js runtime. Start with a `Read` key for read-focused workflows. See [Security](Security) for broader route permissions.

## Build the Docker Image

```bash
git clone https://github.com/MCLifeLeader/seq-mcp.git
cd seq-mcp
docker build -t mcp/seq-otlp .
```

The runtime uses the non-root `node` user. The Dockerfile pins Node.js 24.21.0 / Alpine 3.24 by digest and installs npm 12.2.0.

For builds that also generate and validate Docker MCP Toolkit manifests and refresh the local catalog when Docker MCP is available, use `./build-docker-image.ps1` (PowerShell) or `./build-docker-image.sh` (Bash). These helpers may stop existing containers using the selected image. Use `-SkipDockerMcpCatalogInstall` or `--skip-docker-mcp-catalog-install` to skip catalog installation. See the [README build options](https://github.com/MCLifeLeader/seq-mcp/blob/main/README.md#docker-standalone-run).

## Configure and Run

Supply `SEQ_URL` and `SEQ_API_KEY` through your environment or secret manager before launching. This command assumes both are already set and forwards them without putting the key value in command arguments:

```bash
docker run --rm -i -e SEQ_URL -e SEQ_API_KEY mcp/seq-otlp
```

The same command works in PowerShell. For Docker Desktop and host-local Seq, set `SEQ_URL` to `http://host.docker.internal:10150`; for remote Seq, use an HTTPS URL such as `https://seq.example.com`. Host URLs and `/api` URLs are supported. See [Configuration](Configuration) for Linux host networking and optional limits.

This server uses stdin/stdout for MCP. Keep stdin attached with `-i`, omit a TTY, and use `--rm` for cleanup. Attach it through your MCP client to make tool calls. It exits at stdin EOF or after the idle timeout.

## Compose Helpers

With connection settings already present in the environment or an ignored local `.env` file, run from the project checkout:

```powershell
./scripts/run-mcp-compose.ps1 -Build
```

```bash
./scripts/run-mcp-compose.sh --build
```

- Connection value precedence: explicit script arguments, existing environment, then `.env`.
- Missing `.env` files are created as generic templates; populate the values or provide them through the environment.
- Empty `MCP_IMAGE_TAG` selects `mcp/seq-otlp` (Docker's implicit `latest`). Explicit tags are supported.
- Helpers auto-build when the selected image is unavailable and use `docker compose run` with automatic removal.
- Helpers remove existing containers for the Compose service and any explicitly selected container name before launch.

Do not use `docker compose up -d` for this stdio workflow. See [Container Lifecycle](Container-Lifecycle).

## Local Node Run

Use Node.js **24.21.0** and npm **12.2.0**, as recorded in `.nvmrc` and `package.json`:

```bash
npm install --global npm@12.2.0
npm ci
npm run build
node dist/index.js
```

Set the required environment variables first. Direct Node startup does not load `.env` automatically.

## Command-Based MCP Client Example

For clients that accept an `mcpServers` JSON configuration and inherit the launch environment:

```json
{
  "mcpServers": {
    "seq-otlp": {
      "type": "stdio",
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "-e",
        "SEQ_URL",
        "-e",
        "SEQ_API_KEY",
        "mcp/seq-otlp"
      ]
    }
  }
}
```

Ensure the MCP client process receives both variables; GUI applications may have a different environment from your terminal. Adapt the configuration syntax to your client. For Docker MCP Toolkit, the project provides `catalog/server.yaml`, `catalog/tools.json`, and the generated `catalog/docker-mcp-toolkit.yaml`; the URL is configuration and the API key is a secret.

After connecting, call `seq_agent_guide` and `seq_connection_test`. See [Tools Reference](Tools-Reference).
