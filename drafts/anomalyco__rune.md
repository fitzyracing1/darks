<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10698 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("check", "www", "clippy", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49481469870 — dark (conclusion: `cancelled`), 2026-12-15 06:42 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Likely cause: run cancelled

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49481469693 — dark (conclusion: `cancelled`), 2026-12-15 06:42 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49481469897 — dark (conclusion: `cancelled`), 2026-12-15 06:42 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Likely cause: run cancelled

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49481469977 — dark (conclusion: `cancelled`), 2026-12-15 06:42 UTC
- Dark since: 2026-12-15 00:18 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
