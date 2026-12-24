<!-- dark-draft: DeadInternetStudios/100x-engineer-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: DeadInternetStudios/100x-engineer-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeadInternetStudios/100x-engineer-skill/issues/new
- **Stars:** 9504 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/DeadInternetStudios/100x-engineer-skill/actions/runs/51458383274 — dark (conclusion: `failure`), 2026-12-23 22:57 UTC
- Dark since: 2026-12-23 20:36 UTC (first run of the current streak)
- Job / step: `test (macos-latest, 22)`
- Likely cause: The job was not acquired by Runner of type hosted even after multiple attempts

If this is already known or expected, feel free to close. Thanks for maintaining 100x-engineer-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
