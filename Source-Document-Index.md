## Purpose
This index identifies the repository sources consulted for the 2026-11-30 wiki refresh and the authority used to resolve disagreements.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Highest-Authority Sources

| Question | Source of truth |
|---|---|
| Tool schemas and runtime behavior | `src/index.ts` and related helpers under `src/` |
| Route/method catalog | `src/route-catalog.ts`; current map in `docs/api-map.md` |
| Environment defaults and validation | `src/config.ts`, `src/idle-lifetime.ts`, `compose.mcp.yaml` |
| Tool usage and agent workflow | `docs/tool-reference.md`, `docs/agent-workflows.md`, then `README.md` |
| Runtime and package versions | `.nvmrc`, `package.json`, `Dockerfile`, `package-lock.json` |
| Build/CI gates | `scripts/`, `.github/workflows/` |
| Test definitions and run results | `test/`, `package.json`, linked GitHub Actions run in [Test Inventory](Test-Inventory) |
| Contribution and agent boundaries | `CONTRIBUTING.md`, `AGENTS.md`, `.github/instructions/` |

If a wiki summary conflicts with code, manifests, or a current official Seq API definition, correct the wiki summary and record material repository-documentation drift separately.

## Review Inputs and State

- Project: public repository `MCLifeLeader/seq-mcp`; default branch `main`.
- Project checkout: clean and equal to `origin/main`; exact SHA `50166c84bbc6d888428408ce17e34f386823c8a9`.
- Wiki clone: `https://github.com/MCLifeLeader/seq-mcp.wiki.git`, branch `master`; pages reviewed: all 9 pre-existing Markdown pages, then 6 pages added in this refresh.
- Repository inventory: 70 tracked files at the source SHA; one Node TypeScript server, seven Node test files, two GitHub Actions workflows.
- GitHub metadata checked: default branch/wiki enabled, latest release, merged PR history, repository language and topics.

## Commands and Evidence

| Command / source | Result used |
|---|---|
| `git rev-parse HEAD`; `git status --short`; `git rev-list --count HEAD..origin/main` | Exact source SHA; clean tree; zero commits behind. |
| `python <github-wiki-skill>/scripts/wiki_inventory.py --repo . --wiki-dir ../seq-mcp.wiki --json` | Before/after page inventory; after draft, 15 Markdown pages, zero broken links, zero orphans. |
| `rg -n '^\s*test\(' test` | Static authored top-level test definitions by file; 66 across seven files. |
| GitHub Actions run `46512832197` at exact SHA | `npm test`: 66 tests, 66 pass, 0 fail, 0 skipped; complete Docker validation job succeeded. |
| `.github/workflows/docker-build-validate.yml` | CI command order and separate container/catalog validations. |
| Source files, manifests, `README.md`, and maintained `docs/` pages | Architecture, settings, package/runtime versions, tools, and launch behavior. |

Tests were not run locally for this wiki refresh. No measured coverage report was found; coverage is unavailable. Parameterized-looking loops and repeated assertions inside parent tests were not counted as additional test cases. The CI workflow’s standalone container and configuration checks were kept outside the 66-case test total.

## Refresh Checklist

1. Confirm the default branch and exact source commit.
2. Read every current wiki page and relevant source/manifests/docs/workflows.
3. Reconcile stale behavior and update architecture plus navigation.
4. Record test definitions, discovery/execution evidence, and limitations with exact source SHA.
5. Check links and inventory again before publishing the separate wiki repository.

## Related Pages

[Home](Home) · [Current State and Limitations](Current-State-and-Limitations) · [Wiki Maintenance](Wiki-Maintenance) · [Test Inventory](Test-Inventory)
