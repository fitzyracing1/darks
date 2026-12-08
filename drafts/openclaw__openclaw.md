<!-- dark-draft: openclaw/openclaw -->
<!-- draft-state: ready -->
# Upstream issue draft: openclaw/openclaw

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openclaw/openclaw/issues/new
- **Stars:** 395845 · **Generated:** 2026-12-08T12:45:02.939Z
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

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47984641445 — dark (conclusion: `cancelled`), 2026-12-08 04:11 UTC
- Dark since: 2026-11-29 11:19 UTC (first run of the current streak)
- Likely cause: run cancelled

### Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47984903767 — dark (conclusion: `skipped`), 2026-12-08 04:13 UTC
- Dark since: 2026-11-29 19:32 UTC (first run of the current streak)
- Likely cause: run skipped

### Control UI Locale Refresh (`.github/workflows/control-ui-locale-refresh.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47617029958 — dark (conclusion: `cancelled`), 2026-12-06 06:15 UTC
- Dark since: 2026-12-06 06:15 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openclaw!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
