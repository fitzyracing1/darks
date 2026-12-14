<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49986 · **Generated:** 2026-12-14T01:04:23.517Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("test-impact-artifact", "Release", "Cache warm", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49183266470 — dark (conclusion: `cancelled`), 2026-12-14 00:10 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Likely cause: run cancelled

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

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49183276691 — dark (conclusion: `cancelled`), 2026-12-14 00:10 UTC
- Dark since: 2026-12-13 23:33 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[38/61 eval 5m10s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/OO/UnsafeUseOfThis.bqrs.
[39/61 eval 5m18s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Memory Management/UsingExpiredStackAddress.bqrs.
[40/61 eval 5m20s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/RedundantNullCheckSimple.bqrs.
[41/61 eval 7m34s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-611/XXE.bqrs.
[42/61 eval 10m28s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-079/CgiXss.bqrs.
[43/61 eval 12m41s] Evaluation done; writing results to codeql/cpp-queries/Critical/NewFreeMismatch.bqrs.
[44/61 eval 10m53s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-131/NoSpaceForZeroTerminator.bqrs.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
