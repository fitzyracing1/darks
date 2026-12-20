<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50189 · **Generated:** 2026-12-20T12:37:03.294Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Cache warm", "Release", "Nightly Soak", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50569869131 — dark (conclusion: `failure`), 2026-12-20 02:21 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/76fd2507-20f6-4e6d-a858-50e7dc161370.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/76fd2507-20f6-4e6d-a858-50e7dc161370.sh: line 1: ccache: command not found
/Users/runner/work/_temp/76fd2507-20f6-4e6d-a858-50e7dc161370.sh: line 1: ccache: command not found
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

### Nightly Soak (`.github/workflows/nightly-soak.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50568224655 — dark (conclusion: `failure`), 2026-12-20 02:03 UTC
- Dark since: 2026-12-20 02:03 UTC (first run of the current streak)
- Job / step: `fuzz` → `Fuzz exploration (30 min per target)`
- Likely cause: stat::peak_rss_mb:              656

<details><summary>End of the job log</summary>

```
###### End of recommended dictionary. ######
Done 4738215 runs in 1801 second(s)
stat::number_of_executed_units: 4738215
stat::average_exec_per_sec:     2630
stat::new_units_added:          13829
stat::slowest_unit_time_sec:    0
stat::peak_rss_mb:              656
##[error]Process completed with exit code 1.
```

</details>

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50575725232 — dark (conclusion: `failure`), 2026-12-20 03:27 UTC
- Dark since: 2026-12-20 02:22 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 217 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 3.1 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.1 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 5.9 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 4.7 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.6 s
map: 11424 tests, 336 incomplete, 31006 functions -> /tmp/tmp.jYp5vR5Fth/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 217 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
