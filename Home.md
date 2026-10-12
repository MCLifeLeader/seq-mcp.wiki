# seq-mcp Wiki

seq-mcp is a standalone stdio MCP server for controlled access to a user-owned Datalust Seq instance, including logs and OpenTelemetry data already stored in Seq. Configure `SEQ_URL` and `SEQ_API_KEY` at runtime to connect to your existing Seq server.

The package is `mcp-seq-otlp`, the Docker image is `mcp/seq-otlp`, and the catalog server name is `seq-otlp`.

## Start Here

- [Getting Started](Getting-Started): build, launch, and connect an MCP client.
- [Configuration](Configuration): required settings, limits, and container networking.
- [Tools Reference](Tools-Reference): tool selection and example calls.
- [Container Lifecycle](Container-Lifecycle): idle timeout, keep-alive, shutdown, and cleanup.
- [Security](Security): credentials and least-privilege access.
- [Troubleshooting](Troubleshooting): startup, permissions, and lingering containers.
- [Wiki Maintenance](Wiki-Maintenance): source baseline and future update process.

Start agents with `seq_agent_guide`, then `seq_connection_test` and `seq_starter_overview`. Prefer starter tools for common reads. Generic API tools also expose mutation and administration routes; Seq API key permissions determine access.

## Source Baseline

Wiki updated on **2026-10-12** against the latest `main` commit verified during this update:

| Field                           | Value                                                                                              |
| ------------------------------- | -------------------------------------------------------------------------------------------------- |
| Commit signature (full Git SHA) | `937f690fe34b64b337300a361df9cdc8653b66b0`                                                         |
| Commit link                     | [937f690](https://github.com/MCLifeLeader/seq-mcp/commit/937f690fe34b64b337300a361df9cdc8653b66b0) |
| Commit date                     | `2026-10-12T11:23:58-06:00`                                                                        |
| Commit title                    | Add idle shutdown and refresh MCP dependencies and toolchain (#19)                                 |
| Package version                 | `0.4.1`                                                                                            |

The SHA identifies the exact source revision used for this wiki. See [Wiki Maintenance](Wiki-Maintenance) to compare subsequent changes.

## Project References

- [Project README](https://github.com/MCLifeLeader/seq-mcp/blob/main/README.md)
- [Agent workflows](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/agent-workflows.md)
- [API mapping artifact](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/api-map.md)
- [Seq maintenance playbook](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/seq-mcp-maintenance.md)
- [Docker MCP Registry submission checklist](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/docker-mcp-registry-submission.md)
