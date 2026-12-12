<!-- dark-draft: microsoft/mcp-for-beginners -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/mcp-for-beginners

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/mcp-for-beginners/issues/new
- **Stars:** 17853 · **Generated:** 2026-12-12T12:43:06.829Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sample validation" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sample validation** workflow (`.github/workflows/samples-ci.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/mcp-for-beginners/actions/runs/48583733556 — dark (conclusion: `failure`), 2026-12-10 15:42 UTC
- Dark since: 2026-12-10 15:42 UTC (first run of the current streak)
- Job / step: `nuget / 03-GettingStarted/20-migrate-legacy-peer/solution/csharp`
- Likely cause: The job was not started because it repeatedly failed to be acquired (5 attempts).

If this is already known or expected, feel free to close. Thanks for maintaining mcp-for-beginners!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
