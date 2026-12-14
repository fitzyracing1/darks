<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10583 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("check", "www", "ios", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49230046409 — dark (conclusion: `cancelled`), 2026-12-14 06:49 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Likely cause: run cancelled

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49230046428 — dark (conclusion: `cancelled`), 2026-12-14 06:49 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49230046417 — dark (conclusion: `cancelled`), 2026-12-14 06:49 UTC
- Dark since: 2026-12-14 05:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49230046499 — dark (conclusion: `cancelled`), 2026-12-14 06:49 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
