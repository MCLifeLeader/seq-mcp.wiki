## Purpose
This map identifies the source, documentation, deployment, and validation surfaces in the repository at the reviewed commit.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Top-Level Paths

| Path | Responsibility | State |
|---|---|---|
| `src/` | TypeScript MCP server, Seq clients, input policy, formatting, lifecycle | Active source |
| `test/` | Node built-in test suites (`*.test.mjs`) | Active tests |
| `scripts/` | Image and Compose helpers, catalog generation, Compose validation | Active tooling |
| `docker/` | Container entrypoint | Active runtime support |
| `catalog/` | Docker MCP server, tool, and Toolkit manifests | Active integration artifacts |
| `assets/` | Catalog icon assets | Active support assets |
| `docs/` | Tool reference, agent workflows, API map, maintenance and registry guidance | Maintained docs |
| `.github/workflows/` | CI workflows | Active automation |
| `.github/instructions/`, `.github/skills/` | Repository agent instructions and maintainer guidance | Active guidance |
| `.devcontainer/`, `.vscode/` | Development environment configuration | Optional local tooling |
| `.stubbin/`, `.stubbin-ps/` | Docker stubs used by validation workflows | Test/support fixtures |

## Key Files

| File | Role |
|---|---|
| `package.json`, `package-lock.json`, `.nvmrc`, `tsconfig.json` | Runtime/toolchain versions, scripts, dependency lock, TypeScript build |
| `Dockerfile`, `.dockerignore`, `compose.mcp.yaml`, `.env.example` | Image build, Compose runtime and example configuration |
| `README.md`, `CONTRIBUTING.md`, `AGENTS.md` | User setup, contribution guidance, agent instructions |
| `.github/workflows/docker-build-validate.yml` | Build and validation pipeline |
| `src/index.ts`, `src/route-catalog.ts` | MCP tool registration and canonical HTTP route catalog |
| `docs/api-map.md`, `docs/tool-reference.md` | Route mapping and detailed tool contracts |

## Projects and Runtime

There is one Node.js TypeScript application, built to `dist/` and launched with Node. No separate frontend, library package, Aspire AppHost, OneBox, or Testcontainers project is present at this source revision. Docker and Compose provide the container runtime; Seq is an external service.

## Stale or Historical Surfaces

The root `src/readme.md` is a source-tree document; the public setup guide is the root `README.md`. The wiki’s previous October 2026 pages described Node 24 and older tool/time-window behavior; this refresh updates those claims to match the reviewed source.

## Related Pages

[Architecture](Architecture) · [Getting Started](Getting-Started) · [CI and Validation](CI-and-Validation) · [Wiki Maintenance](Wiki-Maintenance)
