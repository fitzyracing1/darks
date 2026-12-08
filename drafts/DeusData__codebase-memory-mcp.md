<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49763 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("test-impact-artifact", "Nightly Soak", "Release", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47935481395 — dark (conclusion: `failure`), 2026-12-07 22:34 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 211 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_c: 42 tests, 0 incomplete, exit 0, 0.9 s
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 3.3 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.2 s
grammar_probe_f: 206 tests, 0 incomplete, exit 0, 14.8 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.7 s
map: 11004 tests, 325 incomplete, 29752 functions -> /tmp/tmp.hIudc4mtxY/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 211 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

### Nightly Soak (`.github/workflows/nightly-soak.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47596333118 — dark (conclusion: `cancelled`), 2026-12-06 02:04 UTC
- Dark since: 2026-12-06 02:04 UTC (first run of the current streak)
- Job / step: `soak / soak-quick (macos-15, darwin, arm64, cc, c++)` → `Soak legs (quick,query-leak, 240 min each)`
- Likely cause: The job has exceeded the maximum execution time of 6h0m0s

<details><summary>End of the job log</summary>

```
Generating test project (~200 files)...
OK: 377 files in test project
--- Phase 1: start server ---
OK: server running (pid=50118)
--- Phase 2: initial index ---
OK: baseline RSS=8716288 FDs=21
--- Phase 3: workload loop (240m) ---
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47910531169 — dark (conclusion: `failure`), 2026-12-07 20:21 UTC
- Dark since: 2026-12-07 20:21 UTC (first run of the current streak)
- Job / step: `memwaste / event-windows` → `Event lane on this repository`
- Likely cause: rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-lifetime-v1.lock': Device or resource busy

<details><summary>End of the job log</summary>

```
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/activity.db-wal': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/logs/cbm-daemon.log': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/_config.db': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-lifetime.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-participant-group-v1.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-daemon-v1.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-lifetime-v1.lock': Device or resource busy
##[error]Process completed with exit code 1.
```

</details>

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47948745954 — dark (conclusion: `cancelled`), 2026-12-07 23:53 UTC
- Dark since: 2026-12-07 23:53 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[48/61 eval 22m27s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-089/SqlTainted.bqrs.
[49/61 eval 25m41s] Evaluation done; writing results to codeql/cpp-queries/Critical/DoubleFree.bqrs.
[50/61 eval 25m51s] Evaluation done; writing results to codeql/cpp-queries/Critical/UseAfterFree.bqrs.
[51/61 eval 23m8s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-311/CleartextFileWrite.bqrs.
[52/61 eval 24m1s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-311/CleartextTransmission.bqrs.
[53/61 eval 24m28s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-319/UseOfHttp.bqrs.
[54/61 eval 24m52s] Evaluation done; writing results to codeql/cpp-queries/Security/CWE/CWE-120/VeryLikelyOverrunWrite.bqrs.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
