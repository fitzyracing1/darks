<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 498710 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Mutation sweep (`.github/workflows/mutation.yml`): [issue #18955](https://github.com/morluto/rea/issues/18955) "Design Decide the reverse-tools mutation lane: report-only Stryker with a 60-minute PR job, a `node_modules` patch, and 10.6k lines of coverage- and review-round-named tests"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CodeQL production", "CI", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL production (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49229774158 — dark (conclusion: `cancelled`), 2026-12-14 06:47 UTC
- Dark since: 2026-12-13 18:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49229774575 — dark (conclusion: `cancelled`), 2026-12-14 06:47 UTC
- Dark since: 2026-12-14 00:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49229774702 — dark (conclusion: `cancelled`), 2026-12-14 06:47 UTC
- Dark since: 2026-12-14 00:48 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
