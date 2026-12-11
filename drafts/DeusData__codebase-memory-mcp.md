<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49894 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("test-impact-artifact", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/48667061017 — dark (conclusion: `failure`), 2026-12-10 22:54 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 210 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 5.0 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 4.0 s
grammar_probe_f: 102 tests, 0 incomplete, exit 0, 11.1 s
grammar_probe_f_b: 104 tests, 0 incomplete, exit 0, 8.0 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 2.8 s
map: 11031 tests, 325 incomplete, 29842 functions -> /tmp/tmp.j7OgOSUR7F/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 210 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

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
