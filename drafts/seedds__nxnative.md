<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17330 · **Generated:** 2026-12-06T00:56:59.879Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "lint-c" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **lint-c** workflow (`.github/workflows/lint-c.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47547861863 — dark (conclusion: `failure`), 2026-12-05 17:26 UTC
- Dark since: 2026-12-05 17:26 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: bugprone-suspicious-memory-comparison: 2 findings, the baseline still has 5: shrink it (python3 dm/tools/lint_c.py tidy --update) (dm/gfx/nvn/nvn_mtl.m)

<details><summary>End of the job log</summary>

```
[469/474] dm/host/tests/t_vorbis.c: 0 findings
[470/474] dm/host/tests/t_watch_sample.c: 0 findings
[471/474] dm/host/tests/t_web_apple.m: 0 findings
[472/474] dm/host/tests/t_web_stack.c: 0 findings
[473/474] dm/host/thread.c: 1 findings
[474/474] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 162 findings in 62 files, 96 file/check pairs
##[error]bugprone-suspicious-memory-comparison: 2 findings, the baseline still has 5: shrink it (python3 dm/tools/lint_c.py tidy --update)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
