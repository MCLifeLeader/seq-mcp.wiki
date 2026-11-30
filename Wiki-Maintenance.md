## Purpose
This page describes how to refresh the wiki from verified repository state and preserve useful source and test evidence.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Source Baseline

The current wiki review uses full source SHA `50166c84bbc6d888428408ce17e34f386823c8a9`, commit date `2026-11-30T14:04:30-07:00`, title “Improve Seq MCP tool discovery and registration guidance (#23),” and package version `0.4.1`. Update this record and Home whenever a future refresh describes another source revision.

## Refresh Workflow

The wiki is a separate Git repository. Clone it as a sibling to the project checkout, then compare pages against the current default branch.

```powershell
git clone https://github.com/MCLifeLeader/seq-mcp.wiki.git ..\seq-mcp.wiki
git fetch origin main
git show -s --format="%H%n%cI%n%s" origin/main
git diff <previous-source-sha>..origin/main -- README.md package.json .nvmrc Dockerfile compose.mcp.yaml src catalog scripts docs
```

Read all wiki pages and review the project manifests, implementation, docs, catalog files, and CI workflows. Update cross-links and `_Sidebar.md` when pages change. Use source files as authority when summaries disagree.

## Test Evidence Requirements

For each refresh, record the review date and exact full source commit. Count authored test definitions from their source; distinguish framework discovery from definitions and record pass/fail/skipped only from a named execution. Keep parameter loops, snapshots, repeated roles, standalone scripts, and container validations separate from suite case totals. Record exact commands and output or CI run links. If no test run is available, say so. Report coverage only from a measured report; otherwise label it unavailable.

For this review, [Test Inventory](Test-Inventory) records the seven Node test files, 66 authored definitions, and the exact-commit CI execution evidence.

## Source Map for Future Reviews

| Source | Wiki content to verify |
|---|---|
| `src/config.ts`, `src/query-window.ts`, `src/idle-lifetime.ts` | Configuration defaults, query windows, timer behavior |
| `src/index.ts`, `src/seq-client.ts`, `src/route-catalog.ts`, `src/event-stream.ts` | MCP contracts, API routes, request policies, live event capture |
| `package.json`, `.nvmrc`, `Dockerfile` | Runtime versions, scripts, package and image behavior |
| `compose.mcp.yaml`, `scripts/run-mcp-compose.*` | Environment forwarding and launch behavior |
| `catalog/*`, `build-docker-image.*`, `scripts/update-catalog-manifests.ps1` | Toolkit manifests, tool metadata, generation |
| `docs/agent-workflows.md`, `docs/tool-reference.md`, `docs/api-map.md` | Current agent guidance, tool contracts, route inventory |
| `.github/workflows/*`, `test/*` | Automation and test evidence |

## Review Checklist

- Verify branch, clean state, full source SHA, and default branch before describing behavior.
- Keep setup commands aligned with README/scripts and avoid putting credentials in examples.
- Check all wiki links, Mermaid syntax, page dates, and sidebar coverage.
- Record which tests were defined, discovered, and executed; separate other workflow validations.
- Review every architecture component and state boundary on the current branch.

## Related Pages

[Home](Home) · [Repository Structure](Repository-Structure) · [Test Inventory](Test-Inventory) · [CI and Validation](CI-and-Validation)
