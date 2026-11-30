## Purpose
This page reports authored test definitions and the latest verifiable execution evidence for the exact source revision documented by this wiki.

Last reviewed: 2026-11-30 against `main` at [`50166c84bbc6d888428408ce17e34f386823c8a9`](https://github.com/MCLifeLeader/seq-mcp/commit/50166c84bbc6d888428408ce17e34f386823c8a9).

## Test Totals by Framework and Area

The repository uses Node.js built-in `node:test`. The per-file authored count below is the number of top-level `test(...)` declarations; it does not count assertions or loop iterations inside each definition.

| Framework / area | Source files | Authored definitions | Exact-commit CI execution |
|---|---|---:|---|
| `node:test` — unit and component behavior | `connection-probe` (5), `event-stream` (8), `format-and-query-window` (5), `idle-lifetime` (9), `query-result` (4), `seq-client-policy` (6) | 37 | Included in 66 total: pass 66, fail 0, skipped 0 |
| `node:test` — stdio integration / smoke | `stdio-smoke` (29) | 29 | Included in 66 total: pass 66, fail 0, skipped 0 |
| **Total** | 7 files | **66** | **66 pass, 0 fail, 0 skipped** |

## Counting Method and Evidence

- **Review date:** 2026-11-30. **Source commit:** full SHA `50166c84bbc6d888428408ce17e34f386823c8a9`.
- **Authored definitions:** counted with `rg -n '^\s*test\(' test` (equivalently, one top-level `test(` per matching line). Files and counts are listed above; source paths are under `test/`.
- **Discovered and executed cases:** GitHub Actions workflow run [46512832197](https://github.com/MCLifeLeader/seq-mcp/actions/runs/46512832197), job “Build and Validate Container,” checked out this exact SHA. The workflow ran `npm test`; log summary: `tests 66`, `pass 66`, `fail 0`, `skipped 0`. There was no separate discovery-only run.
- **Local run for wiki refresh:** not run. Existing exact-commit CI output is the execution evidence used here.
- **Execution expansions:** loops and repeated assertions remain inside parent definitions and are not additional `node:test` cases. The workflow’s Docker startup/lifecycle and Compose checks are separate validations, not added to the test total.
- **Coverage:** unavailable. No measured coverage report was found; test counts do not imply coverage.

## Additional CI Validation

The same CI job completed successfully at the source SHA. Beyond `npm test`, it ran dependency audit, TypeScript check and build, Docker image build, generated catalog freshness, Compose forwarding validation, required-environment startup checks, and stdio/container lifecycle checks. These workflow validations are not added to the 66 `node:test` cases. See [CI and Validation](CI-and-Validation).

## Related Pages

[CI and Validation](CI-and-Validation) · [Architecture](Architecture) · [Troubleshooting](Troubleshooting) · [Wiki Maintenance](Wiki-Maintenance)
