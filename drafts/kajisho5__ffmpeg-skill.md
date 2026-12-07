<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 14822 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("pages", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47727589310 — dark (conclusion: `cancelled`), 2026-12-07 01:13 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
./brand/favicon.ico
##[end-action id=__actions_upload-pages-artifact.__run;outcome=success;conclusion=success;duration_ms=44]
##[start-action display=Archive artifact;id=__actions_upload-pages-artifact.__run_2]
##[end-action id=__actions_upload-pages-artifact.__run_2;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Archive artifact;id=__actions_upload-pages-artifact.__run_3]
##[end-action id=__actions_upload-pages-artifact.__run_3;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Upload artifact;id=__actions_upload-pages-artifact.upload-artifact]
##[error]The operation was canceled.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47727588892 — dark (conclusion: `failure`), 2026-12-07 01:13 UTC
- Dark since: 2026-12-05 21:38 UTC (first run of the current streak)
- Job / step: `release` → `Publish to npm`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-07T01_13_54_884Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error 404 Not Found - PUT https://registry.npmjs.org/ffmpeg-skill - Not found
npm error 404
npm error 404  The requested resource 'ffmpeg-skill@4.40.11' could not be found or you do not have permission to access it.
npm error 404
npm error 404 Note that you can also install from a
npm error 404 tarball, folder, http url, or git url.
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-07T01_13_54_884Z-debug-0.log
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
