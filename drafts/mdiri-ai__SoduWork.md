<!-- dark-draft: mdiri-ai/SoduWork -->
<!-- draft-state: ready -->
# Upstream issue draft: mdiri-ai/SoduWork

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mdiri-ai/SoduWork/issues/new
- **Stars:** 9811 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Source checks" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Source checks** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/mdiri-ai/SoduWork/actions/runs/47111778777 — dark (conclusion: `failure`), 2026-12-03 13:03 UTC
- Dark since: 2026-12-03 12:06 UTC (first run of the current streak)
- Job / step: `Source HTTP startup (macos-26)`
- Likely cause: The job was not acquired by Runner of type hosted even after multiple attempts

If this is already known or expected, feel free to close. Thanks for maintaining SoduWork!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
