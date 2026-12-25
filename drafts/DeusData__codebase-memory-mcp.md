<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50371 · **Generated:** 2026-12-25T12:39:41.964Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Cache warm", "Release", "CodeQL SAST")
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

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51777170770 — dark (conclusion: `cancelled`), 2026-12-25 11:22 UTC
- Dark since: 2026-12-25 11:22 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Cleaning up existing TRAP files after import...
TRAP files cleaned up (3ms).
Cleaning up scratch directory...
Scratch directory cleaned up (0ms).
[command]/opt/hostedtoolcache/CodeQL/2.27.7/x64/codeql/codeql database bundle /home/runner/work/_temp/codeql_databases/cpp --output=/home/runner/work/_temp/codeql_databases/cpp.zip --name=cpp
Creating bundle metadata for /home/runner/work/_temp/codeql_databases/cpp...
Creating zip file at /home/runner/work/_temp/codeql_databases/cpp.zip.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
