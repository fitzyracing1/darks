<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50495 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Cache warm", "Release", "Nightly Soak")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/52662396611 — dark (conclusion: `failure`), 2026-12-30 02:23 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/09514109-7238-4c35-bb56-02b1adc9f5a1.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/09514109-7238-4c35-bb56-02b1adc9f5a1.sh: line 1: ccache: command not found
/Users/runner/work/_temp/09514109-7238-4c35-bb56-02b1adc9f5a1.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/52378001788 — dark (conclusion: `failure`), 2026-12-28 20:21 UTC
- Dark since: 2026-12-24 20:21 UTC (first run of the current streak)
- Job / step: `test / test-unix (ubuntu-22.04-arm, gcc, g++, 1/2)` → `Test`
- Likely cause: failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)

<details><summary>End of the job log</summary>

```
    #10 0xaae3717a9fec in _start (/home/runner/work/codebase-memory-mcp/codebase-memory-mcp/build/c/test-runner+0x7f29fec)
==129423==ABORTING
────────────────────────────────────────────
  5604 passed, 0 failed, 5 skipped  (222 suites, 4 jobs)
────────────────────────────────────────────
failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)
make: *** [Makefile.cbm:1327: test-par] Error 1
##[error]Process completed with exit code 2.
```

</details>

### Nightly Soak (`.github/workflows/nightly-soak.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/52041853265 — dark (conclusion: `cancelled`), 2026-12-27 02:04 UTC
- Dark since: 2026-12-27 02:04 UTC (first run of the current streak)
- Job / step: `soak / soak-quick-windows` → `Soak legs (quick,query-leak, 240 min each)`
- Likely cause: The job has exceeded the maximum execution time of 6h0m0s

<details><summary>End of the job log</summary>

```
--- Phase 1: start server ---
OK: server running (pid=87560)
--- Phase 2: initial index ---
OK: baseline RSS=13897728 FDs=-1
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
