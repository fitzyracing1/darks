<!-- dark-draft: nvdriver/nvdriver -->
<!-- draft-state: ready -->
# Upstream issue draft: nvdriver/nvdriver

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/nvdriver/nvdriver/issues/new
- **Stars:** 10514 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Build gate" workflow getting cancelled on master since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Build gate** workflow (`.github/workflows/build.yml`) on `master` has been getting cancelled since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/nvdriver/nvdriver/actions/runs/52067803195 — dark (conclusion: `cancelled`), 2026-12-27 06:17 UTC
- Dark since: 2026-12-27 00:22 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining nvdriver!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
