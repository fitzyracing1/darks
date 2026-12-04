<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 21093 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47249899763 — dark (conclusion: `failure`), 2026-12-04 02:13 UTC
- Dark since: 2026-12-03 16:27 UTC (first run of the current streak)
- Job / step: `macos-latest` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-engine --test e2e'

<details><summary>End of the job log</summary>

```
  left: 2
 right: 0
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    a_busy_disk_at_the_start_does_not_stop_the_transfer
test result: FAILED. 111 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 36.62s
error: test failed, to rerun pass `-p mdm-engine --test e2e`
##[error]Process completed with exit code 101.
```

</details>

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47266257798 — dark (conclusion: `cancelled`), 2026-12-04 04:23 UTC
- Dark since: 2026-12-04 04:23 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for pages exists

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
