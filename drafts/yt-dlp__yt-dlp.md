<!-- dark-draft: yt-dlp/yt-dlp -->
<!-- draft-state: ready -->
# Upstream issue draft: yt-dlp/yt-dlp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/yt-dlp/yt-dlp/issues/new
- **Stars:** 215009 · **Generated:** 2026-12-13T01:05:14.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on master ("Release (nightly)", "Quick Test", "Core Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Release (nightly) (`.github/workflows/release-nightly.yml`)

- Latest run on `master`: https://github.com/yt-dlp/yt-dlp/actions/runs/49040144501 — dark (conclusion: `skipped`), 2026-12-12 23:26 UTC
- Dark since: 2026-12-11 23:28 UTC (first run of the current streak)
- Likely cause: run skipped

### Quick Test (`.github/workflows/quick-test.yml`)

- Latest run on `master`: https://github.com/yt-dlp/yt-dlp/actions/runs/49043095268 — dark (conclusion: `skipped`), 2026-12-12 23:58 UTC
- Dark since: 2026-12-12 23:58 UTC (first run of the current streak)
- Likely cause: run skipped

### Core Tests (`.github/workflows/core.yml`)

- Latest run on `master`: https://github.com/yt-dlp/yt-dlp/actions/runs/49043095325 — dark (conclusion: `skipped`), 2026-12-12 23:58 UTC
- Dark since: 2026-12-12 23:58 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining yt-dlp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
