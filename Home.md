# seq-mcp Wiki

This wiki explains how to build, run, secure, and troubleshoot the seq-mcp server.

Repository: https://github.com/MCLifeLeader/seq-mcp
README: https://github.com/MCLifeLeader/seq-mcp/blob/main/README.md

## Start Here

- [Getting Started](Getting-Started)
- [Tools Reference](Tools-Reference)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
- [Maintenance Workflow](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/seq-mcp-maintenance.md)

## What This MCP Server Does

seq-mcp is a standalone MCP server that gives AI agents controlled API access to a user-owned Datalust Seq instance.

Design goals:

- Clear and explicit tool contracts.
- Safe defaults and input validation.
- Structured error handling for MCP clients.

## Required Configuration

The server requires both environment variables:

- `SEQ_URL`
- `SEQ_API_KEY`

Accepted `SEQ_URL` formats:

- Host URL (recommended): `http://localhost:10150`, `https://seq.example.com`
- Full API base URL (also supported): `http://localhost:10150/api`, `https://seq.example.com/api`

## Quick Links

- Build and run: [Getting Started](Getting-Started)
- Tool list and scope: [Tools Reference](Tools-Reference)
- Least-privilege guidance: [Security](Security)
- Runtime issue fixes: [Troubleshooting](Troubleshooting)
- Docker registry submission checklist: https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/docker-mcp-registry-submission.md
