# Getting Started

This page walks through the fastest way to run seq-mcp and connect it to your Seq instance.

## Prerequisites

- A running Datalust Seq instance.
- A Seq API key.
- Docker (recommended) or Node.js LTS.

## Required Environment Variables

- `SEQ_URL`
- `SEQ_API_KEY`

Accepted `SEQ_URL` formats:

- Host URL (recommended): `http://localhost:10150`, `https://seq.example.com`
- Full API URL (also supported): `http://localhost:10150/api`, `https://seq.example.com/api`

If either variable is missing, startup fails with a clear configuration error.

## Option 1: Run with Docker (Recommended)

Build the image:

```bash
docker build -t mcp/seq-otel:latest .
```

Run against local Seq:

```bash
docker run --rm -i \
  -e SEQ_URL=http://host.docker.internal:10150 \
  -e SEQ_API_KEY=your-key \
  mcp/seq-otel:latest
```

Run against remote Seq:

```bash
docker run --rm -i \
  -e SEQ_URL=https://seq.example.com \
  -e SEQ_API_KEY=your-key \
  mcp/seq-otel:latest
```

## Option 2: Use Compose Helper Scripts

PowerShell:

```powershell
./scripts/run-mcp-compose.ps1 -SeqUrl "http://localhost:10150" -SeqApiKey "<YOUR_SEQ_API_KEY>" -ImageTag latest -Build
```

Bash:

```bash
./scripts/run-mcp-compose.sh --seq-url "http://localhost:10150" --seq-api-key "<YOUR_SEQ_API_KEY>" --image-tag latest --build
```

Compose helper behavior:

- Value precedence: explicit args -> environment variables -> `.env`.
- If `.env` is missing, scripts create a template.
- Image tag precedence: explicit tag -> environment -> `.env` -> `latest`.

## Option 3: Local Node Run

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

## MCP Client Config Example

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

## Next Step

After startup, use [Tools Reference](Tools-Reference) to pick the right tool family for your workflow.
