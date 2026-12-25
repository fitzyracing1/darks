<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 20772 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Test", "PR hygiene", "APK", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Test (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51741266717 — dark (conclusion: `cancelled`), 2026-12-25 06:40 UTC
- Dark since: 2026-12-25 06:33 UTC (first run of the current streak)
- Likely cause: run cancelled

### PR hygiene (`.github/workflows/pr-hygiene.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51741241942 — dark (conclusion: `cancelled`), 2026-12-25 06:40 UTC
- Dark since: 2026-12-25 06:33 UTC (first run of the current streak)
- Likely cause: run cancelled

### APK (`.github/workflows/apk.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51741266768 — dark (conclusion: `cancelled`), 2026-12-25 06:40 UTC
- Dark since: 2026-12-25 06:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### Docker (`.github/workflows/docker.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51741266678 — dark (conclusion: `cancelled`), 2026-12-25 06:40 UTC
- Dark since: 2026-12-25 06:40 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
