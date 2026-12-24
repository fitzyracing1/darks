<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50342 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Cache warm" workflow failing on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Cache warm** workflow (`.github/workflows/cache-warm.yml`) on `main` has been failing since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/51490864864 — dark (conclusion: `failure`), 2026-12-24 02:22 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Job / step: `warm-unix (macos-15-intel, cc, c++)` → `ccache stats`
- Likely cause: /Users/runner/work/_temp/24a13ce7-faac-485a-a35b-f0202bf8859b.sh: line 1: ccache: command not found

<details><summary>End of the job log</summary>

```
Built: build/c/codebase-memory-mcp
cc -arch x86_64 -mmacosx-version-min=14.0  -o build/c/test-runner \
		build/c/t/tests/test_main.o build/c/t/tests/test_coverage_children.o build/c/t/tests/test_coverage_parent_failure.o build/c/t/tests/test_arena.o build/c/t/tests/test_hash_table.o build/c/t/tests/test_dyn_array.o build…
		build/c/mimalloc.o build/c/sqlite3.o  build/c/grammar_ada.o build/c/grammar_agda.o build/c/grammar_apex.o build/c/grammar_arkts.o build/c/grammar_assembly.o build/c/grammar_astro.o build/c/grammar_awk.o build/c/gramma…
		-lm -lstdc++ -lpthread -lz -fsanitize=address,undefined -fno-omit-frame-pointer
/Users/runner/work/_temp/24a13ce7-faac-485a-a35b-f0202bf8859b.sh: line 1: ccache: command not found
/Users/runner/work/_temp/24a13ce7-faac-485a-a35b-f0202bf8859b.sh: line 1: ccache: command not found
##[error]Process completed with exit code 127.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
