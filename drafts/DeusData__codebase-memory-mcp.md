<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49888 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("test-impact-artifact", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48605375767 — dark (conclusion: `cancelled`), 2026-12-10 17:32 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47910531169 — dark (conclusion: `failure`), 2026-12-07 20:21 UTC
- Dark since: 2026-12-07 20:21 UTC (first run of the current streak)
- Job / step: `memwaste / event-windows` → `Event lane on this repository`
- Likely cause: rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-lifetime-v1.lock': Device or resource busy

<details><summary>End of the job log</summary>

```
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/activity.db-wal': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/logs/cbm-daemon.log': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/cache/_config.db': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-lifetime.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-participant-group-v1.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-daemon-v1.lock': Device or resource busy
rm: cannot remove '/c/Users/runneradmin/cbm-mw.ynMsGf/rt/cbm-daemon-c888acc3ae367a1e/cbm-version-cohort-lifetime-v1.lock': Device or resource busy
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
