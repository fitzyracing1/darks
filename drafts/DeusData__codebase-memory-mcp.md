<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50363 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Cache warm", "test-impact-artifact", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51708812411 — dark (conclusion: `failure`), 2026-12-25 02:22 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/69d2a604-0e6d-4b35-ae83-76e2b67dbb09.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/69d2a604-0e6d-4b35-ae83-76e2b67dbb09.sh: line 1: ccache: command not found
/Users/runner/work/_temp/69d2a604-0e6d-4b35-ae83-76e2b67dbb09.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
```

</details>

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51718600151 — dark (conclusion: `failure`), 2026-12-25 03:39 UTC
- Dark since: 2026-12-24 16:41 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 202 file error(s): internal/cbm/ac.c 255-255,256-256

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 4.1 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.7 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 8.1 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 6.3 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 2.1 s
map: 12031 tests, 340 incomplete, 32556 functions -> /tmp/tmp.0R2q9eWxC3/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 202 file error(s): internal/cbm/ac.c 255-255,256-256
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51660708245 — dark (conclusion: `failure`), 2026-12-24 20:21 UTC
- Dark since: 2026-12-24 20:21 UTC (first run of the current streak)
- Job / step: `test / test-windows (windows-11-arm, CLANGARM64, aarch64, 2/4)` → `Test`
- Likely cause: failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)

<details><summary>End of the job log</summary>

```
  37 passed, 1 failed, 25 skipped
────────────────────────────────────────────
────────────────────────────────────────────
  2518 passed, 1 failed, 37 skipped  (220 suites, 4 jobs)
────────────────────────────────────────────
failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)
make: *** [Makefile.cbm:1327: test-par] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
