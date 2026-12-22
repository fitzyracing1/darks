<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50251 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("Cache warm", "Nightly Soak", "Release", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Cache warm (`.github/workflows/cache-warm.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50953437048 — dark (conclusion: `failure`), 2026-12-22 02:23 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/2f25e554-0a8a-4edd-a1f8-6d231ce99746.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/2f25e554-0a8a-4edd-a1f8-6d231ce99746.sh: line 1: ccache: command not found
/Users/runner/work/_temp/2f25e554-0a8a-4edd-a1f8-6d231ce99746.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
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

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50890643857 — dark (conclusion: `failure`), 2026-12-21 20:21 UTC
- Dark since: 2026-12-21 20:21 UTC (first run of the current streak)
- Job / step: `security / license-gate` → `License provenance audit (byte-identity vs upstream)`
- Likely cause: PROVENANCE AUDIT FAILED: 1 unexplained verdict(s)

<details><summary>End of the job log</summary>

```
=== everything that is NOT byte-identical ===
  grammars/assembly: MANUAL-VERIFIED [RETAINED-MIT (upstream RubixDev/tree-sitter-assembly deleted from GitHub)]
  grammars/dotenv: DIFFERS [pnx/tree-sitter-dotenv]
  grammars/pine: MANUAL-VERIFIED [PROVENANCE-NOTICE (upstream kvarenzn/tree-sitter-pine declares ISC, ships no license file)]
  vendored/sqlite3: FIRST-PARTY-NOTICE [own public-domain notice (sqlite has no upstream LICENSE)]
full results: /tmp/audit_licenses_results.json
PROVENANCE AUDIT FAILED: 1 unexplained verdict(s)
##[error]Process completed with exit code 1.
```

</details>

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50988174449 — dark (conclusion: `cancelled`), 2026-12-22 06:13 UTC
- Dark since: 2026-12-22 05:33 UTC (first run of the current streak)
- Job / step: `analyze (c-cpp, manual, codeql-cpp)` → `Build for CodeQL analysis (full)`
- Likely cause: Canceling since a higher priority waiting request for codeql-c-cpp-refs/heads/main exists

<details><summary>End of the job log</summary>

```
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w -Iinternal/cbm -Iinternal/cbm/vendored/ts_runtime/include -Iinternal/cbm/vendored/ts_runtime/src   -c -o build/c/prod_grammar_zsh.o internal/cbm/grammar_zsh.c
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w -Iinternal/cbm -Iinternal/cbm/vendored/ts_runtime/include -Iinternal/cbm/vendored/ts_runtime/src   -c -o build/c/prod_ts_runtime.o internal/cbm/ts_runtime.c
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w -Iinternal/cbm -Iinternal/cbm/vendored/ts_runtime/include -Iinternal/cbm/vendored/ts_runtime/src    -MMD -MP -MF build/c/prod_lsp_all.d -c -o build/c/prod_lsp_all.o internal/cbm/l…
g++   -std=c++14 -Wall -Wextra -Werror -Wno-unused-parameter -Iinternal/cbm -Iinternal/cbm/vendored/ts_runtime/include -O2   -w -Iinternal/cbm/vendored -c -o build/c/prod_preprocessor.o internal/cbm/preprocessor.cpp
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w  -Iinternal/cbm -c -o build/c/prod_lz4.o internal/cbm/vendored/lz4/lz4.c
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w  -Iinternal/cbm/vendored/lz4 -c -o build/c/prod_lz4hc.o internal/cbm/vendored/lz4/lz4hc.c
gcc   -std=c11 -D_DEFAULT_SOURCE -O2 -w  -Iinternal/cbm/vendored/zstd -c -o build/c/prod_zstd.o internal/cbm/vendored/zstd/zstd.c
##[error]The operation was canceled.
```

</details>

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50988174602 — dark (conclusion: `cancelled`), 2026-12-22 06:13 UTC
- Dark since: 2026-12-22 05:33 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
