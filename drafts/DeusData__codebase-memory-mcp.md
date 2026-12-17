<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50113 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("test-impact-artifact", "Cache warm", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/50113454786 — dark (conclusion: `cancelled`), 2026-12-17 17:25 UTC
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

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/49384338310 — dark (conclusion: `failure`), 2026-12-14 20:24 UTC
- Dark since: 2026-12-14 20:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
