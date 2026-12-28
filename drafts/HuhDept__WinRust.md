<!-- dark-draft: HuhDept/WinRust -->
<!-- draft-state: ready -->
# Upstream issue draft: HuhDept/WinRust

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/HuhDept/WinRust/issues/new
- **Stars:** 18626 · **Generated:** 2026-12-28T12:40:59.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/HuhDept/WinRust/actions/runs/52288336307 — dark (conclusion: `failure`), 2026-12-28 11:46 UTC
- Dark since: 2026-12-28 11:22 UTC (first run of the current streak)
- Job / step: `build` → `Clippy and tests`
- Likely cause: check: FAILED in D:\a\WinRust\WinRust

<details><summary>End of the job log</summary>

```
612 ~                 )
    |
Some errors have detailed explanations: E0061, E0308, E0599.
For more information about an error, try `rustc --explain E0061`.
error: could not compile `plugin-launcher` (test "install-journal") due to 5 previous errors
warning: build failed, waiting for other jobs to finish...
check: FAILED in D:\a\WinRust\WinRust
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining WinRust!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
