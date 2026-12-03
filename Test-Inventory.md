## Purpose
This page reports authored test definitions and the latest verifiable execution evidence for the exact source revision documented by this wiki.

Last reviewed: 2026-12-02 against `main` at [`8f5f2f6946d80f34efddc62d246ee6708872f3b7`](https://github.com/MCLifeLeader/seq-mcp/commit/8f5f2f6946d80f34efddc62d246ee6708872f3b7).

## Test Totals by Framework and Area

The repository uses Node.js built-in `node:test`. The per-file authored count below is the number of top-level `test(...)` declarations; it does not count assertions or loop iterations inside each definition.

| Framework / area | Source files | Authored definitions | Exact-commit CI execution |
|---|---|---:|---|
| `node:test` / unit and component | `connection-probe` (5), `event-stream` (8), `format-and-query-window` (5), `query-result` (4), `seq-client-policy` (6) | 28 | 28 passed |
| `node:test` / stdio integration and smoke | `stdio-lifecycle` (3), `stdio-smoke` (29) | 32 | 32 passed |
| **Total** | 7 files | **60** | **60 pass, 0 fail, 0 skipped** |

## Counting Method and Evidence

- **Review date:** 2026-12-02. **Source commit:** full SHA `8f5f2f6946d80f34efddc62d246ee6708872f3b7`.
- **Authored definitions:** counted with `rg -n '^\s*test\(' test` (equivalently, one top-level `test(` per matching line). Files and counts are listed above; source paths are under `test/`.
- **Discovered and executed cases:** GitHub Actions workflow run [47015677649](https://github.com/MCLifeLeader/seq-mcp/actions/runs/47015677649), job “Build and Validate Container,” checked out this exact SHA. The workflow ran `npm test`; log summary: `tests 60`, `pass 60`, `fail 0`, `skipped 0`. There was no separate discovery-only run.
- **Local run for wiki refresh:** not run. Existing exact-commit CI output is the execution evidence used here.
- **Execution expansions:** loops and repeated assertions stay within their parent definitions. CI repeated one authored case against its Docker image in a separate run.
- **Coverage:** unavailable. No measured coverage report was found; test counts do not imply coverage.

## Additional CI Validation

The Docker regression repeats one authored stdio lifecycle case using the built image and a local HTTP stub for Seq. The run discovered and passed one case with zero failures or skips. CI set `SEQ_MCP_TEST_DOCKER_IMAGE=mcp/seq-otlp:latest` and ran:

```bash
node --test --test-name-pattern="query Seq after" test/stdio-lifecycle.test.mjs
```

The job also passed independent dependency, build, catalog, Compose, startup, EOF, and SIGTERM checks. See [CI and Validation](CI-and-Validation). The standalone live Seq contract command (`npm run validate:live-contract`) has no execution evidence in these workflows and was not run for this refresh.

## Related Pages

[CI and Validation](CI-and-Validation) · [Architecture](Architecture) · [Troubleshooting](Troubleshooting) · [Wiki Maintenance](Wiki-Maintenance)
