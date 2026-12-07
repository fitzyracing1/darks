<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 492033 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CodeQL production" workflow getting cancelled on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CodeQL production** workflow (`.github/workflows/codeql.yml`) on `main` has been getting cancelled since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/47817331825 — dark (conclusion: `cancelled`), 2026-12-07 12:10 UTC
- Dark since: 2026-12-07 06:29 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
