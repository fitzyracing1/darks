<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13774 · **Generated:** 2026-12-09T18:39:51.195Z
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

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48370852079 — dark (conclusion: `cancelled`), 2026-12-09 18:11 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48356322084 — dark (conclusion: `cancelled`), 2026-12-09 17:01 UTC
- Dark since: 2026-12-09 05:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### Plugin index (`.github/workflows/plugins-index.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48361235450 — dark (conclusion: `cancelled`), 2026-12-09 17:24 UTC
- Dark since: 2026-12-09 17:24 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
