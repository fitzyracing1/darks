<!-- dark-draft: 51bodila/all-uncensored-ai -->
<!-- draft-state: ready -->
# Upstream issue draft: 51bodila/all-uncensored-ai

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/51bodila/all-uncensored-ai/issues/new
- **Stars:** 8717 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "End-to-end" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **End-to-end** workflow (`.github/workflows/e2e.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/51bodila/all-uncensored-ai/actions/runs/50758490054 — dark (conclusion: `failure`), 2026-12-21 08:16 UTC
- Dark since: 2026-12-14 09:27 UTC (first run of the current streak)
- Job / step: `e2e macos-latest`
- Likely cause: The job was not acquired by Runner of type hosted even after multiple attempts

If this is already known or expected, feel free to close. Thanks for maintaining all-uncensored-ai!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
