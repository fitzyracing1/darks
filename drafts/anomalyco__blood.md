<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 13755 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("ci", "Crypto constant-time (BINSEC/Rel)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52033163952 — dark (conclusion: `cancelled`), 2026-12-27 00:42 UTC
- Dark since: 2026-12-25 12:24 UTC (first run of the current streak)
- Likely cause: run cancelled

### Crypto constant-time (BINSEC/Rel) (`.github/workflows/crypto-binsec.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52030424323 — dark (conclusion: `cancelled`), 2026-12-27 00:17 UTC
- Dark since: 2026-12-27 00:17 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
