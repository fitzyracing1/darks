<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 19539 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Review" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Review** workflow (`.github/workflows/pr-review.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51310081439 — dark (conclusion: `cancelled`), 2026-12-23 10:31 UTC
- Dark since: 2026-12-23 10:31 UTC (first run of the current streak)
- Job / step: `pr-review (4526)`
- Likely cause: Canceling since a higher priority waiting request for pr-review-4526 exists

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
