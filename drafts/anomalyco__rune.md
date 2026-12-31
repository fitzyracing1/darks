<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15568 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "check")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52929631261 — dark (conclusion: `cancelled`), 2026-12-31 08:14 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52962769939 — dark (conclusion: `cancelled`), 2026-12-31 12:15 UTC
- Dark since: 2026-12-31 12:15 UTC (first run of the current streak)
- Job / step: `wasm-check`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
