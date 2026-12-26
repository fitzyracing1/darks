<!-- dark-draft: isaacs/node-glob -->
<!-- draft-state: ready -->
# Upstream issue draft: isaacs/node-glob

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/isaacs/node-glob/issues/new
- **Stars:** 8714 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/isaacs/node-glob/actions/runs/51902751751 — dark (conclusion: `failure`), 2026-12-26 05:25 UTC
- Dark since: 2026-12-26 05:22 UTC (first run of the current streak)
- Job / step: `build (26.x, windows-latest, bash)` → `Run Tests`
- Likely cause: fail: 0 failed, 231 passed, 60 skipped, 14 uncovered ranges (run 1: ubq failures 1)

<details><summary>End of the job log</summary>

```
skip test/memfs.ts > /* > cwd=undefined > passing in fs argument: this test does not work on windows
skip test/memfs.ts > /x > cwd=/ > mocking the fs: this test does not work on windows
skip test/memfs.ts > /x > cwd=/ > passing in fs argument: this test does not work on windows
skip test/memfs.ts > /x > cwd=undefined > mocking the fs: this test does not work on windows
skip test/memfs.ts > /x > cwd=undefined > passing in fs argument: this test does not work on windows
14 ranges of code ran in no test, and the configuration has "coverage": "full". See them: ubq uncovered
fail: 0 failed, 231 passed, 60 skipped, 14 uncovered ranges (run 1: ubq failures 1)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining node-glob!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
