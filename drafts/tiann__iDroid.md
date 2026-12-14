<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 12435 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "APK" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **APK** workflow (`.github/workflows/apk.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/49282749430 — dark (conclusion: `failure`), 2026-12-14 12:08 UTC
- Dark since: 2026-12-14 12:08 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: The job was not acquired by Runner of type hosted even after multiple attempts

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
