<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 18331 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Language smoke", "Plugin index")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/53014038564 — dark (conclusion: `cancelled`), 2026-12-31 18:07 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/53014007539 — dark (conclusion: `cancelled`), 2026-12-31 18:07 UTC
- Dark since: 2026-12-28 10:15 UTC (first run of the current streak)
- Likely cause: run cancelled

### Plugin index (`.github/workflows/plugins-index.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/53007535912 — dark (conclusion: `cancelled`), 2026-12-31 17:21 UTC
- Dark since: 2026-12-28 21:21 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
