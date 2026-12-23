<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 19274 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "APK" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **APK** workflow (`.github/workflows/apk.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51262227863 — dark (conclusion: `cancelled`), 2026-12-23 06:05 UTC
- Dark since: 2026-12-23 06:03 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
