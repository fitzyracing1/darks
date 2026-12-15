<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50019 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("test-impact-artifact", "Cache warm", "Nightly Soak", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49402280339 — dark (conclusion: `failure`), 2026-12-14 21:53 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 4.4 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.9 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 8.8 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 7.1 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 2.4 s
map: 11159 tests, 334 incomplete, 30238 functions -> /tmp/tmp.0HrJiHlcAj/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 212 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49198789933 — dark (conclusion: `failure`), 2026-12-14 02:29 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: The action 'Install ccache (macOS)' has timed out after 10 minutes.

<details><summary>End of the job log</summary>

```
==> Applying 631e2f82a32ef016299ebb1af66efeae0161f68e.patch
==> Applying b89858b83d68d7e29e0c5b0bb803f8a68271710c.patch
==> ./configure --disable-silent-rules --disable-examples-build --with-openssl -
==> make install
🍺  /usr/local/Cellar/libssh2/1.11.1_7: 201 files, 1.3MB, built in 31 seconds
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

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49402280457 — dark (conclusion: `cancelled`), 2026-12-14 21:53 UTC
- Dark since: 2026-12-14 18:04 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[25/61 eval 3.8s] Evaluation done; writing results to codeql/cpp-queries/Telemetry/ExtractorInformation.bqrs.
Starting evaluation of codeql/cpp-queries/Telemetry/MissingIncludes.ql.
[26/61 eval 1ms] Evaluation done; writing results to codeql/cpp-queries/Telemetry/MissingIncludes.bqrs.
Starting evaluation of codeql/cpp-queries/Telemetry/SucceededIncludes.ql.
[27/61 eval 39ms] Evaluation done; writing results to codeql/cpp-queries/Telemetry/SucceededIncludes.bqrs.
[28/61 eval 2m17s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-704/WcharCharConversion.bqrs.
[29/61 eval 5m38s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Format/SnprintfOverflow.bqrs.
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49384338310 — dark (conclusion: `failure`), 2026-12-14 20:24 UTC
- Dark since: 2026-12-14 20:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
