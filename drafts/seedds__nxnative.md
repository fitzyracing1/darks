<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 16988 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "lint-c" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **lint-c** workflow (`.github/workflows/lint-c.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46291693839 — dark (conclusion: `failure`), 2026-11-29 17:49 UTC
- Dark since: 2026-11-29 10:26 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: logical expression is always false [misc-redundant-expression] (1 in this file, the baseline has 0) (dm/host/tests/t_nfc.c:150)

<details><summary>End of the job log</summary>

```
[430/434] dm/host/tests/t_watch_sample.c: 0 findings
[431/434] dm/host/tests/t_web_apple.m: 0 findings
[432/434] dm/host/tests/t_web_stack.c: 0 findings
[433/434] dm/host/thread.c: 1 findings
[434/434] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 169 findings in 64 files, 100 file/check pairs
dm/host/tests/t_nfc.c: bugprone-command-processor: 1 findings, the baseline has 0
##[error]calling 'system' uses a command processor [bugprone-command-processor] (1 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
