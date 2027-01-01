<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 17291 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Extensions", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Extensions (`.github/workflows/publish-extensions.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52216465032 — dark (conclusion: `skipped`), 2026-12-28 03:23 UTC
- Dark since: 2026-12-28 03:23 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/53063422880 — dark (conclusion: `cancelled`), 2027-01-01 00:37 UTC
- Dark since: 2027-01-01 00:21 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
