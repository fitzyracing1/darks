<!-- dark-draft: rollup/rollup -->
<!-- draft-state: ready -->
# Upstream issue draft: rollup/rollup

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rollup/rollup/issues/new
- **Stars:** 26316 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on master since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/build-and-tests.yml`) on `master` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/rollup/rollup/actions/runs/48091198987 — dark (conclusion: `failure`), 2026-12-08 15:15 UTC
- Dark since: 2026-12-08 15:15 UTC (first run of the current streak)
- Job / step: `Coverage and Additional Tests` → `Fail if the coverage run failed`
- Likely cause: The coverage run failed; see the Build and run tests with coverage step

<details><summary>End of the job log</summary>

```
[test:only:coverage]
[test:only:coverage]       at Context.<anonymous> (test/watch/index.js:3605:11)
[test:only:coverage]
[test:only:coverage]
[test:only:coverage]
[test:only:coverage] npm run test:only:coverage exited with code 1
Rust coverage report written to coverage/rust.lcov
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rollup!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
