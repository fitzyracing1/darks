<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 22226 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "Bugs: Android", [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "Ideas: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47993698663 — dark (conclusion: `failure`), 2026-12-08 05:22 UTC
- Dark since: 2026-12-06 16:36 UTC (first run of the current streak)
- Job / step: `windows-7-x64` → `Tests`
- Likely cause: error: test failed, to rerun pass '-p mdm-engine --test memory'

<details><summary>End of the job log</summary>

```
thread 'memory_held_for_the_disk_stays_within_its_cap' (2568) panicked at crates\engine\tests\memory.rs:90:5:
57 MiB allocated at most, for 32 MiB held
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    memory_held_for_the_disk_stays_within_its_cap
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 6.00s
error: test failed, to rerun pass `-p mdm-engine --test memory`
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
