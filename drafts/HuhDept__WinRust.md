<!-- dark-draft: HuhDept/WinRust -->
<!-- draft-state: ready -->
# Upstream issue draft: HuhDept/WinRust

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/HuhDept/WinRust/issues/new
- **Stars:** 21253 · **Generated:** 2026-12-31T06:43:31.490Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/HuhDept/WinRust/actions/runs/52909714457 — dark (conclusion: `failure`), 2026-12-31 05:36 UTC
- Dark since: 2026-12-30 18:11 UTC (first run of the current streak)
- Job / step: `build` → `Clippy and tests`
- Likely cause: check: FAILED in D:\a\WinRust\WinRust

<details><summary>End of the job log</summary>

```
    |
388 | ...   let row = Row { avail: 0, display_date: None, name: "folder".into(), dir: true, size: SIZE_UNKNOWN, time: 0, icon: -1, thumb:...
    |                 ^^^ missing `created` and `duration`
For more information about this error, try `rustc --explain E0063`.
error: could not compile `rust-explorer` (bin "rust-explorer" test) due to 1 previous error
warning: build failed, waiting for other jobs to finish...
check: FAILED in D:\a\WinRust\WinRust
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining WinRust!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
