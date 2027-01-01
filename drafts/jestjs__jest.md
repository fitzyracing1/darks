<!-- dark-draft: jestjs/jest -->
<!-- draft-state: ready -->
# Upstream issue draft: jestjs/jest

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/jestjs/jest/issues/new
- **Stars:** 45463 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Node CI" workflow getting cancelled on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Node CI** workflow (`.github/workflows/nodejs.yml`) on `main` has been getting cancelled since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/53123117270 — dark (conclusion: `cancelled`), 2027-01-01 10:04 UTC
- Dark since: 2027-01-01 00:36 UTC (first run of the current streak)
- Job / step: `Node LTS on Ubuntu with leak detection`
- Likely cause: The run was canceled by @SimenB.

If this is already known or expected, feel free to close. Thanks for maintaining jest!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
