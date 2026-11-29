<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 12303 · **Generated:** 2026-11-29T00:57:10.775Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("pages", "tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46198062027 — dark (conclusion: `cancelled`), 2026-11-28 22:43 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `deploy`
- Likely cause: Canceling since a higher priority waiting request for pages exists

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46188226258 — dark (conclusion: `cancelled`), 2026-11-28 20:47 UTC
- Dark since: 2026-11-28 12:25 UTC (first run of the current streak)
- Job / step: `test (macos-latest, py3.10, 3/3)`
- Likely cause: Canceling since a higher priority waiting request for tests-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
