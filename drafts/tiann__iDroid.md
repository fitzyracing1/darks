<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 17604 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Review" workflow getting cancelled on main since 2026-12-20
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Review** workflow (`.github/workflows/pr-review.yml`) on `main` has been getting cancelled since 2026-12-20. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/50631958714 — dark (conclusion: `cancelled`), 2026-12-20 13:34 UTC
- Dark since: 2026-12-20 13:34 UTC (first run of the current streak)
- Job / step: `discover`
- Likely cause: Canceling since a higher priority waiting request for pr-review-discover-sweep exists

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
