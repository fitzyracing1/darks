<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17088 · **Generated:** 2026-12-01T07:00:37.107Z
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

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46592825403 — dark (conclusion: `cancelled`), 2026-12-01 06:44 UTC
- Dark since: 2026-11-29 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46589454984 — dark (conclusion: `failure`), 2026-12-01 06:18 UTC
- Dark since: 2026-12-01 03:15 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: calling 'system' uses a command processor [bugprone-command-processor] (2 in this file, the baseline has 1) (dm/host/tests/t_save_sync.c:1383)

<details><summary>End of the job log</summary>

```
[435/439] dm/host/tests/t_watch_sample.c: 0 findings
[436/439] dm/host/tests/t_web_apple.m: 0 findings
[437/439] dm/host/tests/t_web_stack.c: 0 findings
[438/439] dm/host/thread.c: 1 findings
[439/439] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 169 findings in 63 files, 98 file/check pairs
dm/gfx/tests/t_keysnap.m: clang-analyzer-unix.Stream: 2 findings, the baseline has 0
##[error]File position of the stream might be 'indeterminate' after a failed operation. Can cause undefined behavior [clang-analyzer-unix.Stream] (2 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
