<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17354 · **Generated:** 2026-12-06T12:40:03.728Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "lint-c" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **lint-c** workflow (`.github/workflows/lint-c.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47641382838 — dark (conclusion: `failure`), 2026-12-06 10:59 UTC
- Dark since: 2026-12-06 09:01 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: comparing object representation of type 'float' which does not have a unique object representation; consider comparing the values manually [bugprone-suspicious-memory-comparison] (1 in this file, the baseline has 0) (dm/gfx/tests/t_draw_upload.m:147)

<details><summary>End of the job log</summary>

```
[471/475] dm/host/tests/t_watch_sample.c: 0 findings
[472/475] dm/host/tests/t_web_apple.m: 0 findings
[473/475] dm/host/tests/t_web_stack.c: 0 findings
[474/475] dm/host/thread.c: 1 findings
[475/475] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 163 findings in 63 files, 97 file/check pairs
dm/gfx/tests/t_draw_upload.m: bugprone-suspicious-memory-comparison: 1 findings, the baseline has 0
##[error]comparing object representation of type 'float' which does not have a unique object representation; consider comparing the values manually [bugprone-suspicious-memory-comparison] (1 in this file, the baseline h…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
