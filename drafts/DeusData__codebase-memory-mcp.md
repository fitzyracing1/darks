<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50029 · **Generated:** 2026-12-15T06:52:27.288Z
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

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49472013069 — dark (conclusion: `cancelled`), 2026-12-15 05:33 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Likely cause: run cancelled

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49447059295 — dark (conclusion: `failure`), 2026-12-15 02:28 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/9ba396bc-c470-4384-9d09-6537a0faca77.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/9ba396bc-c470-4384-9d09-6537a0faca77.sh: line 1: ccache: command not found
/Users/runner/work/_temp/9ba396bc-c470-4384-9d09-6537a0faca77.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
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

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49472055973 — dark (conclusion: `cancelled`), 2026-12-15 05:34 UTC
- Dark since: 2026-12-14 18:04 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Cleaning up existing TRAP files after import...
TRAP files cleaned up (4ms).
Cleaning up scratch directory...
Scratch directory cleaned up (0ms).
[command]/opt/hostedtoolcache/CodeQL/2.27.7/x64/codeql/codeql database bundle /home/runner/work/_temp/codeql_databases/cpp --output=/home/runner/work/_temp/codeql_databases/cpp.zip --name=cpp
Creating bundle metadata for /home/runner/work/_temp/codeql_databases/cpp...
Creating zip file at /home/runner/work/_temp/codeql_databases/cpp.zip.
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
