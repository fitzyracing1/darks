<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 22129 · **Generated:** 2026-12-29T18:39:01.569Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("ci", "nightly", "Ratchet diff")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52585421416 — dark (conclusion: `cancelled`), 2026-12-29 18:25 UTC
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

### Ratchet diff (`.github/workflows/ratchet-diff.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52585409274 — dark (conclusion: `cancelled`), 2026-12-29 18:25 UTC
- Dark since: 2026-12-29 18:25 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
