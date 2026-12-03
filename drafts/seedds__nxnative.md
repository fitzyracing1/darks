<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17209 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("tests", "lint-c")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47145077396 — dark (conclusion: `cancelled`), 2026-12-03 15:58 UTC
- Dark since: 2026-11-29 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47138295143 — dark (conclusion: `failure`), 2026-12-03 15:25 UTC
- Dark since: 2026-12-02 14:09 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: too few arguments to function call, expected 8, have 7 [clang-diagnostic-error] (7 in this file, the baseline has 0) (dm/host/tests/t_fs_archive.c:183)

<details><summary>End of the job log</summary>

```
[460/464] dm/host/tests/t_watch_sample.c: 0 findings
[461/464] dm/host/tests/t_web_apple.m: 0 findings
[462/464] dm/host/tests/t_web_stack.c: 0 findings
[463/464] dm/host/thread.c: 1 findings
[464/464] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 177 findings in 66 files, 102 file/check pairs
dm/host/tests/t_err.c: bugprone-unsafe-functions: 1 findings, the baseline has 0
##[error]function 'rewind' has no error detection; 'fseek' should be used instead [bugprone-unsafe-functions] (1 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
