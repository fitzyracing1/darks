<!-- dark-draft: DEEIX-AI/Winc -->
<!-- draft-state: ready -->
# Upstream issue draft: DEEIX-AI/Winc

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DEEIX-AI/Winc/issues/new
- **Stars:** 8337 · **Generated:** 2026-12-29T12:42:13.188Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on dev since 2026-12-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `dev` has been failing since 2026-12-29. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/DEEIX-AI/Winc/actions/runs/52517578429 — dark (conclusion: `failure`), 2026-12-29 12:10 UTC
- Dark since: 2026-12-29 06:21 UTC (first run of the current streak)
- Job / step: `test (macOS)`
- Likely cause: The job was not acquired by Runner of type hosted even after multiple attempts

If this is already known or expected, feel free to close. Thanks for maintaining Winc!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
