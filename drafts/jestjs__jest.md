<!-- dark-draft: jestjs/jest -->
<!-- draft-state: ready -->
# Upstream issue draft: jestjs/jest

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/jestjs/jest/issues/new
- **Stars:** 45474 · **Generated:** 2026-12-25T12:39:41.964Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Node Nightly CI (`.github/workflows/nightly.yml`): [issue #16382](https://github.com/jestjs/jest/issues/16382) "Failed build: Node Nightly CI"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow getting cancelled on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been getting cancelled since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/51780682347 — dark (conclusion: `cancelled`), 2026-12-25 11:51 UTC
- Dark since: 2026-12-25 11:46 UTC (first run of the current streak)
- Job / step: `Create or update the version PR`
- Likely cause: Canceling since a higher priority waiting request for release-version exists

If this is already known or expected, feel free to close. Thanks for maintaining jest!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
