<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 14620 · **Generated:** 2026-12-06T12:40:03.728Z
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

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47497186889 — dark (conclusion: `cancelled`), 2026-12-05 08:04 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/jekyll-build-pages@44a6e6beabd48582f863aeeb6cb2151cc1716697`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-e28aaabb-21bd-422f-89f7-4bb7931b5559.config
/home/runner/work/_temp/git-credentials-e28aaabb-21bd-422f-89f7-4bb7931b5559.config
/github/runner_temp/git-credentials-e28aaabb-21bd-422f-89f7-4bb7931b5559.config
/github/runner_temp/git-credentials-e28aaabb-21bd-422f-89f7-4bb7931b5559.config
Removing credentials config '/home/runner/work/_temp/git-credentials-e28aaabb-21bd-422f-89f7-4bb7931b5559.config'
build_pages: 18 pages, 86 assets -> _pages
##[command]/usr/bin/docker run --name ghcrioactionsjekyllbuildpagesv1013_d81dea --label 472931 --workdir /github/workspace --rm -e "GITHUB_PAGES" -e "INPUT_SOURCE" -e "INPUT_DESTINATION" -e "INPUT_FUTURE" -e "INPUT_BUIL…
##[error]The operation was canceled.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47572302515 — dark (conclusion: `failure`), 2026-12-05 21:38 UTC
- Dark since: 2026-12-05 21:38 UTC (first run of the current streak)
- Job / step: `release` → `Publish to npm`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-05T21_39_14_590Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error 404 Not Found - PUT https://registry.npmjs.org/ffmpeg-skill - Not found
npm error 404
npm error 404  'ffmpeg-skill@4.40.9' is not in this registry.
npm error 404
npm error 404 Note that you can also install from a
npm error 404 tarball, folder, http url, or git url.
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-05T21_39_14_590Z-debug-0.log
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
