## Purpose
This page describes repository automation and the verification gates evidenced by the checked-in workflows.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Workflows

| Workflow | Trigger / scope | Main checks |
|---|---|---|
| `Docker Build And Validate` (`.github/workflows/docker-build-validate.yml`) | Manual; pushes to `main` and pull requests touching container, catalog, source, test, or build manifests | Install/audit dependencies, tests, type check/build, Docker image build, catalog freshness, Compose config, startup contract, stdio EOF and SIGTERM, and a Seq event lookup over an initialized Docker stdio session after idle. |
| `Copilot Setup Steps` (`.github/workflows/copilot-setup-steps.yml`) | Manual; pushes/PRs touching agent guidance, docs, package, or TypeScript configuration | Install dependencies, type check/build, validate required Copilot instruction and skill files and documentation references. |

Both workflows use read-only `contents` permission and Ubuntu runners. The Docker validation workflow uses `.nvmrc` and npm `12.2.3`; it may use Docker during image and container checks. No deployment or publish job is defined in these workflows.

## Exact-Commit Evidence

The Docker workflow run [47015677649](https://github.com/MCLifeLeader/seq-mcp/actions/runs/47015677649) ran against source commit `8f5f2f6946d80f34efddc62d246ee6708872f3b7` on 2026-12-02 and completed successfully. Its “Test” step ran `npm test` and reported 60 tests, 60 pass, 0 fail, 0 skipped. The same run reports the other validation steps passing, including one repeat of the idle regression in Docker; see [Test Inventory](Test-Inventory) for the test-count method and limits.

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
