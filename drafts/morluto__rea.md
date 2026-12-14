<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 499329 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Mutation sweep (`.github/workflows/mutation.yml`): [issue #18955](https://github.com/morluto/rea/issues/18955) "Design Decide the reverse-tools mutation lane: report-only Stryker with a 60-minute PR job, a `node_modules` patch, and 10.6k lines of coverage- and review-round-named tests"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CodeQL production" workflow getting cancelled on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CodeQL production** workflow (`.github/workflows/codeql.yml`) on `main` has been getting cancelled since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49318327278 — dark (conclusion: `cancelled`), 2026-12-14 15:11 UTC
- Dark since: 2026-12-14 15:11 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
