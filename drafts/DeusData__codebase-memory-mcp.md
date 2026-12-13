<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49953 · **Generated:** 2026-12-13T01:05:14.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("test-impact-artifact", "Release", "Cache warm")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49004518472 — dark (conclusion: `failure`), 2026-12-12 17:33 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 3.1 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.0 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 6.1 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 5.0 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.6 s
map: 11078 tests, 325 incomplete, 30057 functions -> /tmp/tmp.NSEiQDU6Tm/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48639580923 — dark (conclusion: `failure`), 2026-12-10 20:24 UTC
- Dark since: 2026-12-10 20:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48919267346 — dark (conclusion: `cancelled`), 2026-12-12 02:27 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `Install ccache (macOS)`
- Likely cause: The job has exceeded the maximum execution time of 1h0m0s

<details><summary>End of the job log</summary>

```
==> Applying b89858b83d68d7e29e0c5b0bb803f8a68271710c.patch
==> ./configure --disable-silent-rules --disable-examples-build --with-openssl -
==> make install
🍺  /usr/local/Cellar/libssh2/1.11.1_7: 201 files, 1.3MB, built in 55 seconds
==> Upgrading ccache dependency: cmake (4.4.3 -> 4.5.1)
==> ./bootstrap --prefix=/usr/local/Cellar/cmake/4.5.1 --no-system-libs --parall
==> make
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
