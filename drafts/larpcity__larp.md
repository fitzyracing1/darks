<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 16101 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Radicle P2P Mirror", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Radicle P2P Mirror (`.github/workflows/radicle-mirror.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48908306142 — dark (conclusion: `cancelled`), 2026-12-12 00:47 UTC
- Dark since: 2026-12-10 00:40 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48908306134 — dark (conclusion: `cancelled`), 2026-12-12 00:47 UTC
- Dark since: 2026-12-12 00:01 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
