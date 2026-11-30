## Purpose
This page describes repository automation and the verification gates evidenced by the checked-in workflows.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Workflows

| Workflow | Trigger / scope | Main checks |
|---|---|---|
| `Docker Build And Validate` (`.github/workflows/docker-build-validate.yml`) | Manual; pushes to `main` and pull requests touching container, catalog, source, test, or build manifests | Install/audit dependencies, tests, type check/build, Docker image build, catalog freshness, Compose config, startup contract, and stdio lifecycle. |
| `Copilot Setup Steps` (`.github/workflows/copilot-setup-steps.yml`) | Manual; pushes/PRs touching agent guidance, docs, package, or TypeScript configuration | Install dependencies, type check/build, validate required Copilot instruction and skill files and documentation references. |

Both workflows use read-only `contents` permission and Ubuntu runners. The Docker validation workflow uses `.nvmrc` and npm `12.2.3`; it may use Docker during image and container checks. No deployment or publish job is defined in these workflows.

## Exact-Commit Evidence

The Docker workflow run [46512832197](https://github.com/MCLifeLeader/seq-mcp/actions/runs/46512832197) ran against source commit `50166c84bbc6d888428408ce17e34f386823c8a9` on 2026-11-30 and completed successfully. Its “Test” step ran `npm test` and reported 66 tests, 66 pass, 0 fail, 0 skipped. The same run reports the non-suite validation steps passing; see [Test Inventory](Test-Inventory) for the test-count method and limits.

## Local Commands

The package scripts define the standard developer checks:

```bash
npm ci
npm run check
npm test
npm run format
npm run build
```

`npm test` runs the TypeScript build followed by `node --test`. `npm run validate:live-contract` exercises the configured live Seq API and requires credentials and network access; it is not part of the standard CI test count.

## Related Pages

[Getting Started](Getting-Started) · [Test Inventory](Test-Inventory) · [Troubleshooting](Troubleshooting) · [Wiki Maintenance](Wiki-Maintenance)
