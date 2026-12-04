<!-- dark-draft: openclaw/openclaw -->
<!-- draft-state: ready -->
# Upstream issue draft: openclaw/openclaw

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openclaw/openclaw/issues/new
- **Stars:** 395630 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Docs", "Control UI Locale Refresh")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47190396065 — dark (conclusion: `cancelled`), 2026-12-03 19:55 UTC
- Dark since: 2026-11-29 11:19 UTC (first run of the current streak)
- Likely cause: run cancelled

### Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/46464886953 — dark (conclusion: `skipped`), 2026-11-30 16:42 UTC
- Dark since: 2026-12-02 17:28 UTC (first run of the current streak)
- Likely cause: run skipped

### Control UI Locale Refresh (`.github/workflows/control-ui-locale-refresh.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47190395540 — dark (conclusion: `cancelled`), 2026-12-03 19:55 UTC
- Dark since: 2026-12-03 19:55 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openclaw!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
