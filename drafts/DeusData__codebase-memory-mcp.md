<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49929 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "test-impact-artifact" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **test-impact-artifact** workflow (`.github/workflows/test-impact-artifact.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48890451921 — dark (conclusion: `failure`), 2026-12-11 22:35 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 2.0 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 1.3 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 5.5 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 3.8 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.0 s
map: 11069 tests, 320 incomplete, 30047 functions -> /tmp/tmp.KS4GgDLWuj/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
