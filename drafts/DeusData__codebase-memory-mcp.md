<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50118 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("test-impact-artifact", "Cache warm", "Release", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50188500568 — dark (conclusion: `cancelled`), 2026-12-18 00:01 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Likely cause: run cancelled

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49958665643 — dark (conclusion: `failure`), 2026-12-17 02:22 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/fe31d8bf-5917-4a14-b48b-abff1078e096.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/fe31d8bf-5917-4a14-b48b-abff1078e096.sh: line 1: ccache: command not found
/Users/runner/work/_temp/fe31d8bf-5917-4a14-b48b-abff1078e096.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50148991181 — dark (conclusion: `failure`), 2026-12-17 20:21 UTC
- Dark since: 2026-12-14 20:24 UTC (first run of the current streak)
- Job / step: `test / test-windows (windows-latest, CLANG64, x86_64, 2/4)` → `Pin the CLANG64 toolchain (LLVM 22.1.8, mingw-w64 r426)`
- Likely cause: warning: failed to retrieve some files

<details><summary>End of the job log</summary>

```
error: failed retrieving file 'mingw-w64-clang-x86_64-compiler-rt-22.1.8-3-any.pkg.tar.zst' from repo.msys2.org : Failed to connect to repo.msys2.org:443 after 2743 ms: Could not connect to server
error: failed retrieving file 'mingw-w64-clang-x86_64-crt-14.0.0.r426.g4564ee4b5-1-any.pkg.tar.zst' from repo.msys2.org : Failed to connect to repo.msys2.org:443 after 2745 ms: Could not connect to server
warning: failed to retrieve some files
 mingw-w64-clang-x86_64-clang-22.1.8-3-any downloading...
 mingw-w64-clang-x86_64-clang-libs-22.1.8-3-any downloading...
 mingw-w64-clang-x86_64-compiler-rt-22.1.8-3-any downloading...
 mingw-w64-clang-x86_64-crt-14.0.0.r426.g4564ee4b5-1-any downloading...
##[error]Process completed with exit code 255.
```

</details>

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50188500930 — dark (conclusion: `cancelled`), 2026-12-18 00:01 UTC
- Dark since: 2026-12-17 22:14 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[34/61 eval 5m30s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Memory Management/PointerOverflow.bqrs.
[35/61 eval 4m42s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Memory Management/SuspiciousCallToStrncat.bqrs.
[36/61 eval 5m42s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Memory Management/ReturnStackAllocatedMemory.bqrs.
[37/61 eval 8m20s] Evaluation done; writing results to codeql/cpp-queries/Critical/IncorrectCheckScanf.bqrs.
[38/61 eval 6m16s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/OO/UnsafeUseOfThis.bqrs.
[39/61 eval 6m24s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/Memory Management/UsingExpiredStackAddress.bqrs.
[40/61 eval 6m28s] Evaluation done; writing results to codeql/cpp-queries/Likely Bugs/RedundantNullCheckSimple.bqrs.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
