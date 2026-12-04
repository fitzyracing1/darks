<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 21162 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2492](https://github.com/anefzaoui/misterdownloadmanager/issues/2492) "Android: TalkBack can't read the app's screens (AccessKit tree never reaches Android)", [issue #2458](https://github.com/anefzaoui/misterdownloadmanager/issues/2458) "Android browser: broken icons (the reload button and others)", [issue #2478](https://github.com/anefzaoui/misterdownloadmanager/issues/2478) "Android browser: ignores Look = Dark (toolbar and bars stay light)", [issue #2516](https://github.com/anefzaoui/misterdownloadmanager/issues/2516) "i18n: texts in crates/app/src/android/*.rs are never extracted", [issue #2466](https://github.com/anefzaoui/misterdownloadmanager/issues/2466) "Android: design refinement (palette, colour use, components, type, icons, motion, accessibility)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47267973235 — dark (conclusion: `failure`), 2026-12-04 04:37 UTC
- Dark since: 2026-12-03 16:27 UTC (first run of the current streak)
- Job / step: `ubuntu-latest` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-engine --test e2e'

<details><summary>End of the job log</summary>

```
  left: 1
 right: 0
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    a_busy_disk_at_the_start_does_not_stop_the_transfer
test result: FAILED. 111 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 50.06s
error: test failed, to rerun pass `-p mdm-engine --test e2e`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
