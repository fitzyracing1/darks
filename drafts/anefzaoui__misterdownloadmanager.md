<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 27103 · **Generated:** 2026-12-25T12:39:41.964Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "🐞 Bugs: Android", [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "💡 Ideas: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/51773085592 — dark (conclusion: `failure`), 2026-12-25 10:49 UTC
- Dark since: 2026-12-25 04:46 UTC (first run of the current streak)
- Job / step: `windows-7-x86` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-engine --test new_address'

<details><summary>End of the job log</summary>

```
    "Failed: the download link has expired (refresh the download address)",
]
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    a_comparison_goes_on_over_links_that_end
test result: FAILED. 18 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 22.73s
error: test failed, to rerun pass `-p mdm-engine --test new_address`
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
