<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 14856 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Windows Native CI (`.github/workflows/windows.yml`): [issue #2034](https://github.com/anomalyco/blood/issues/2034) "compiler `dev` cannot be compiled for Windows: `fstat` is reachable from the test runner", [issue #354](https://github.com/anomalyco/blood/issues/354) "compiler --emit staticlib for Windows and Intel Macs"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("ci", "nightly", "Crypto constant-time (BINSEC/Rel)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52108585879 — dark (conclusion: `cancelled`), 2026-12-27 12:28 UTC
- Dark since: 2026-12-25 12:24 UTC (first run of the current streak)
- Likely cause: run cancelled

### nightly (`.github/workflows/nightly.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52096705292 — dark (conclusion: `failure`), 2026-12-27 10:43 UTC
- Dark since: 2026-12-27 10:43 UTC (first run of the current streak)
- Job / step: `rss-stress (large-pkg peak RSS + full lint, Linux)` → `Measure peak RSS on large packages and full lint`
- Likely cause: test-http failed (fail (2))

<details><summary>End of the job log</summary>

```
note: test verdict cache disabled for pkg/ui/terminal: native link inputs could not be proved
{"profile":1,"mode":"on","top_k":10,"wall_ns":54886085779,"stage_ns":54872165841,"unattributed_ns":13919938,"exclusive_stage_ns":54872165841,"unaccounted_wall_ns":13919938,"startup_ns":120165,"identity_ns":72697,"teardo…
ok listed=0 picked=2047 executed=2047 passed=2047 failed=0 skipped=0 refused=0
check-http: status=ok wall=7.02s maxrss=3309.7 MiB (3389128 KiB)
{"profile":1,"mode":"on","top_k":10,"wall_ns":6920434029,"stage_ns":6919958734,"unattributed_ns":475295,"exclusive_stage_ns":6919958734,"unaccounted_wall_ns":475295,"startup_ns":57958,"identity_ns":74970,"teardown_ns":3…
ok: check
test-http: status=fail (2) wall=32.08s maxrss=3540.2 MiB (3625132 KiB)
##[error]test-http failed (fail (2))
```

</details>

### Crypto constant-time (BINSEC/Rel) (`.github/workflows/crypto-binsec.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52106372779 — dark (conclusion: `cancelled`), 2026-12-27 12:09 UTC
- Dark since: 2026-12-27 12:09 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
