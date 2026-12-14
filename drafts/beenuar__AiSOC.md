<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 10006 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish Images" workflow getting cancelled on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish Images** workflow (`.github/workflows/publish-images.yml`) on `main` has been getting cancelled since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49264658058 — dark (conclusion: `cancelled`), 2026-12-14 10:24 UTC
- Dark since: 2026-12-14 09:53 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
