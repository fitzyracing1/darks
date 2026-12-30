<!-- dark-draft: yetone/alma -->
<!-- draft-state: ready -->
# Upstream issue draft: yetone/alma

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/yetone/alma/issues/new
- **Stars:** 8256 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow getting cancelled on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been getting cancelled since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/yetone/alma/actions/runs/52813773172 — dark (conclusion: `cancelled`), 2026-12-30 18:31 UTC
- Dark since: 2026-12-30 18:18 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining alma!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
