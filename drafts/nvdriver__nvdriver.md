<!-- dark-draft: nvdriver/nvdriver -->
<!-- draft-state: ready -->
# Upstream issue draft: nvdriver/nvdriver

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/nvdriver/nvdriver/issues/new
- **Stars:** 10539 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Build gate", "Future-generation documentation")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Build gate (`.github/workflows/build.yml`)

- Latest run on `master`: https://github.com/nvdriver/nvdriver/actions/runs/52108794401 — dark (conclusion: `cancelled`), 2026-12-27 12:30 UTC
- Dark since: 2026-12-27 00:22 UTC (first run of the current streak)
- Likely cause: run cancelled

### Future-generation documentation (`.github/workflows/generation-documentation.yml`)

- Latest run on `master`: https://github.com/nvdriver/nvdriver/actions/runs/52108794388 — dark (conclusion: `cancelled`), 2026-12-27 12:30 UTC
- Dark since: 2026-12-27 12:13 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining nvdriver!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
