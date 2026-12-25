<!-- dark-draft: storytold/craft-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/craft-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/craft-anything/issues/new
- **Stars:** 55717 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "FreeBSD" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **FreeBSD** workflow (`.github/workflows/freebsd.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/craft-anything/actions/runs/51709194070 — dark (conclusion: `failure`), 2026-12-25 02:25 UTC
- Dark since: 2026-12-25 02:25 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   2.019s] ( 756/6522) craft-anything-ai rebuild::tests::a_busy_stop_lock_never_fails_a_request
        PASS [   4.054s] ( 757/6522) craft-anything-ai rebuild::tests::a_build_says_when_it_waits_for_an_analysis_started_earlier
────────────
     Summary [  18.375s] 757/6522 tests run: 756 passed, 1 failed, 40 skipped
        FAIL [   0.030s] ( 754/6522) craft-anything-ai rebuild::tests::a_ghidra_that_cannot_decompile_here_is_not_promised_to_the_builder
warning: 5765/6522 tests were not run due to test failure (run with --no-fail-fast to run all tests, or run with --max-fail)
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining craft-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
