<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 21887 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "Ideas: Android", [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "Bugs: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47674268348 — dark (conclusion: `failure`), 2026-12-06 16:38 UTC
- Dark since: 2026-12-06 16:36 UTC (first run of the current streak)
- Job / step: `windows-7-x64` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-app --lib'

<details><summary>End of the job log</summary>

```
---- helpers::tests::the_helpers_page_downloads_nothing_unasked stdout ----
thread 'helpers::tests::the_helpers_page_downloads_nothing_unasked' (2856) panicked at crates\app\src\helpers.rs:2155:13:
assertion failed: offer.installable(Tool::YtDlp)
failures:
    helpers::tests::the_helpers_page_downloads_nothing_unasked
test result: FAILED. 1276 passed; 1 failed; 7 ignored; 0 measured; 0 filtered out; finished in 36.69s
error: test failed, to rerun pass `-p mdm-app --lib`
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
