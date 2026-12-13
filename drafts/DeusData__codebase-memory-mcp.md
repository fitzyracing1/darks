<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49965 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("test-impact-artifact", "Release", "Cache warm", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49062388520 — dark (conclusion: `failure`), 2026-12-13 03:36 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 4.4 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 3.0 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 9.4 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 7.2 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 2.4 s
map: 11078 tests, 324 incomplete, 30057 functions -> /tmp/tmp.08hWG1NNGk/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48639580923 — dark (conclusion: `failure`), 2026-12-10 20:24 UTC
- Dark since: 2026-12-10 20:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49056533906 — dark (conclusion: `failure`), 2026-12-13 02:28 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: The action 'Install ccache (macOS)' has timed out after 10 minutes.

<details><summary>End of the job log</summary>

```
==> Applying 631e2f82a32ef016299ebb1af66efeae0161f68e.patch
==> Applying b89858b83d68d7e29e0c5b0bb803f8a68271710c.patch
==> ./configure --disable-silent-rules --disable-examples-build --with-openssl -
==> make install
🍺  /usr/local/Cellar/libssh2/1.11.1_7: 201 files, 1.3MB, built in 24 seconds
==> Upgrading ccache dependency: cmake (4.4.3 -> 4.5.1)
==> ./bootstrap --prefix=/usr/local/Cellar/cmake/4.5.1 --no-system-libs --parall
##[error]The action 'Install ccache (macOS)' has timed out after 10 minutes.
```

</details>

### Nightly Soak (`.github/workflows/nightly-soak.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49054516999 — dark (conclusion: `cancelled`), 2026-12-13 02:05 UTC
- Dark since: 2026-12-13 02:05 UTC (first run of the current streak)
- Job / step: `soak / soak-quick-windows-arm64` → `Soak legs (quick,query-leak, 240 min each)`
- Likely cause: The job has exceeded the maximum execution time of 6h0m0s

<details><summary>End of the job log</summary>

```
--- Phase 1: start server ---
OK: server running (pid=78478)
--- Phase 2: initial index ---
OK: baseline RSS=15728640 FDs=-1
--- Phase 3: workload loop (240m) ---
Terminate batch job (Y/N)?
^C
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
