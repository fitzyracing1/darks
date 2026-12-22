<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50267 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Cache warm", "Nightly Soak", "Release", +1 more)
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

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51118208764 — dark (conclusion: `failure`), 2026-12-22 17:06 UTC
- Dark since: 2026-12-22 17:06 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 217 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 3.4 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.3 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 6.9 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 5.5 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.8 s
map: 11543 tests, 337 incomplete, 31287 functions -> /tmp/tmp.PeggRzlaHH/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 217 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
