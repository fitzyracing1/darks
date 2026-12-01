<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66022 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Benchmarks" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Benchmarks** workflow (`.github/workflows/benchmarks.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46516856216 — dark (conclusion: `failure`), 2026-11-30 21:27 UTC
- Dark since: 2026-11-30 21:27 UTC (first run of the current streak)
- Job / step: `benchmark (6/8)` → `Run benchmarks`
- Likely cause: Installation of CodSpeed CLI with version 5.8.0 failed.

<details><summary>End of the job log</summary>

```
[command]/usr/bin/tar -xf /home/runner/work/_temp/0bd8ff34-205a-446c-ae71-be0352354f04/cache.tzst -P -C /home/runner/work/webpack/webpack --use-compress-program unzstd
Cache restored successfully
Cache restored from key: codspeed-instruments-simulation-ubuntu-26.04-X64-7.0.0-1020-azure-5.8.0
##[end-action id=__CodSpeedHQ_action_2.__actions_cache;outcome=success;conclusion=success;duration_ms=899]
##[start-action display=Lookup installer hash;id=__CodSpeedHQ_action_2.installer-hash]
##[end-action id=__CodSpeedHQ_action_2.installer-hash;outcome=success;conclusion=success;duration_ms=72]
##[start-action display=Install CodSpeed runner;id=__CodSpeedHQ_action_2.__run]
##[error]Installation of CodSpeed CLI with version 5.8.0 failed.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
