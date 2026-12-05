<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 14394 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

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

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
