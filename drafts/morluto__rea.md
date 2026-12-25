<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 510666 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CodeQL production", "CI", "Scorecard analysis", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL production (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/51828770079 — dark (conclusion: `cancelled`), 2026-12-25 18:24 UTC
- Dark since: 2026-12-25 05:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/51828770305 — dark (conclusion: `cancelled`), 2026-12-25 18:24 UTC
- Dark since: 2026-12-25 05:51 UTC (first run of the current streak)
- Likely cause: run cancelled

### Scorecard analysis (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/51828759738 — dark (conclusion: `cancelled`), 2026-12-25 18:24 UTC
- Dark since: 2026-12-25 06:23 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/51828770362 — dark (conclusion: `cancelled`), 2026-12-25 18:24 UTC
- Dark since: 2026-12-25 06:27 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
