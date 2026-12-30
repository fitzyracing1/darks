<!-- dark-draft: DEEIX-AI/Winc -->
<!-- draft-state: ready -->
# Upstream issue draft: DEEIX-AI/Winc

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DEEIX-AI/Winc/issues/new
- **Stars:** 9278 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on dev since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `dev` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/DEEIX-AI/Winc/actions/runs/52801238766 — dark (conclusion: `failure`), 2026-12-30 17:20 UTC
- Dark since: 2026-12-30 16:58 UTC (first run of the current streak)
- Job / step: `test (Windows)` → `Test`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Doc-tests winc_watch
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p winc-backend --lib`
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Winc!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
