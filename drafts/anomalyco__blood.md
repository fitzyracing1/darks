<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 21299 · **Generated:** 2026-12-29T12:42:13.188Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Windows Native CI (`.github/workflows/windows.yml`): [issue #11273](https://github.com/anomalyco/blood/issues/11273) "Publish Windows ARM64 (aarch64-pc-windows-msvc) compiler and tool release archives", [issue #354](https://github.com/anomalyco/blood/issues/354) "compiler --emit staticlib for Windows and Intel Macs", [issue #10745](https://github.com/anomalyco/blood/issues/10745) "Windows ARM64: add native self-hosting and C ABI checks to nightly CI"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("ci", "nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52520357231 — dark (conclusion: `cancelled`), 2026-12-29 12:26 UTC
- Dark since: 2026-12-29 06:31 UTC (first run of the current streak)
- Likely cause: run cancelled

### nightly (`.github/workflows/nightly.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52503685923 — dark (conclusion: `failure`), 2026-12-29 10:44 UTC
- Dark since: 2026-12-29 10:44 UTC (first run of the current streak)
- Job / step: `bconform (freshly built apps/*, Linux)` → `Run process behavior matrix`
- Likely cause: Process behavior DIFFs found; see the nightly-bconform-report artifact.

<details><summary>End of the job log</summary>

```
PASS bwc locale-character-count-c@wc
PASS bwc locale-character-count-utf8@wc
DIFF bwc locale-word-count-c@wc — stdoutTrimmed: expected "2", got "3"
PASS bwc locale-word-count-utf8@wc
bwc: 10 PASS 1 DIFF 2 SKIP
TOTAL 85 PASS 1 DIFF 23 SKIP
JSON /home/runner/_work/_temp/bconform-report.json
##[error]Process behavior DIFFs found; see the nightly-bconform-report artifact.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
