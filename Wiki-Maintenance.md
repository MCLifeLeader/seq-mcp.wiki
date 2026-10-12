# Wiki Maintenance

## Source Commit Signature

This wiki was reviewed against `main` at **`937f690fe34b64b337300a361df9cdc8653b66b0`**, verified on **2026-10-12**.

- [Source commit](https://github.com/MCLifeLeader/seq-mcp/commit/937f690fe34b64b337300a361df9cdc8653b66b0)
- Commit date: `2026-10-12T11:23:58-06:00`
- Title: **Add idle shutdown and refresh MCP dependencies and toolchain (#19)**
- Package version: **0.4.1**

The full Git SHA is the documentation baseline. Update this baseline and the [Home](Home) table whenever the wiki is refreshed against a newer source revision.

## Updating the Wiki

The wiki is a separate Git repository:

```bash
git clone https://github.com/MCLifeLeader/seq-mcp.wiki.git
```

From a project checkout, fetch current `main`, record its signature, and compare changes since the baseline:

```bash
git fetch origin main
git show -s --format="%H%n%cI%n%s" origin/main
git diff 937f690fe34b64b337300a361df9cdc8653b66b0..origin/main -- README.md package.json .nvmrc Dockerfile compose.mcp.yaml src catalog scripts docs
```

Check implementation and checked-in artifacts before rewriting instructions:

| Source                                                   | Wiki content to review                                              |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| `src/config.ts`, `src/idle-lifetime.ts`                  | Environment defaults, accepted ranges, lifecycle.                   |
| `src/index.ts`, `src/seq-client.ts`                      | Tool schemas, timer resets, route validation, errors, limits.       |
| `package.json`, `.nvmrc`, `Dockerfile`                   | Node/npm versions, package version, image behavior.                 |
| `compose.mcp.yaml`, `scripts/run-mcp-compose.*`          | Forwarded variables, helper precedence, build and cleanup behavior. |
| `catalog/*`, `build-docker-image.*`                      | Catalog configuration, secrets, tool inventory, build options.      |
| `docs/agent-workflows.md`, `docs/seq-mcp-maintenance.md` | Agent examples and Seq API maintenance process.                     |

Follow the repository's `.github` instructions. Use Datalust's first-party documentation for endpoint and permission changes; the [Seq maintenance playbook](https://github.com/MCLifeLeader/seq-mcp/blob/main/docs/seq-mcp-maintenance.md) covers that broader workflow.

Before publishing, check Markdown formatting, local page links, sample JSON, environment names, and commands. Keep `_Sidebar.md` aligned with available pages. Verify `main` has not advanced since the recorded baseline, then commit and push wiki changes to its current default branch. The wiki currently uses `master`.

Future source changes do not automatically update these pages; use the recorded SHA to determine what needs review.
