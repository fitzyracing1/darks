<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66013 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Github Actions", "Benchmarks")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50929807369 — dark (conclusion: `cancelled`), 2026-12-21 23:54 UTC
- Dark since: 2026-12-21 13:18 UTC (first run of the current streak)
- Job / step: `validate-legacy-node`
- Likely cause: The run was canceled by @alexander-akait.

### Benchmarks (`.github/workflows/benchmarks.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50929807333 — dark (conclusion: `cancelled`), 2026-12-21 23:54 UTC
- Dark since: 2026-12-21 23:15 UTC (first run of the current streak)
- Job / step: `benchmark (4/8)`
- Likely cause: The run was canceled by @alexander-akait.

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
