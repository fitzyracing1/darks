<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17281 · **Generated:** 2026-12-05T00:54:11.061Z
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

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47454665488 — dark (conclusion: `cancelled`), 2026-12-05 00:28 UTC
- Dark since: 2026-12-04 16:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47400629368 — dark (conclusion: `failure`), 2026-12-04 18:42 UTC
- Dark since: 2026-12-04 16:55 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: Potential leak of an object of type 'NSArray *' [clang-analyzer-osx.cocoa.RetainCount] (1 in this file, the baseline has 0) (dm/host/tests/t_kbd_hid_mac.m:77)

<details><summary>End of the job log</summary>

```
[467/471] dm/host/tests/t_watch_sample.c: 0 findings
[468/471] dm/host/tests/t_web_apple.m: 0 findings
[469/471] dm/host/tests/t_web_stack.c: 0 findings
[470/471] dm/host/thread.c: 1 findings
[471/471] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 166 findings in 63 files, 97 file/check pairs
dm/host/tests/t_kbd_hid_mac.m: clang-analyzer-osx.cocoa.RetainCount: 1 findings, the baseline has 0
##[error]Potential leak of an object of type 'NSArray *' [clang-analyzer-osx.cocoa.RetainCount] (1 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
