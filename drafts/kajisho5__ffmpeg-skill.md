<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 15708 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/48614275623 — dark (conclusion: `cancelled`), 2026-12-10 18:16 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/configure-pages@45bfe0192ca1faeb007ade9deae92b16b8254a0d`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
includeif.gitdir:/github/workspace/.git/worktrees/*.path
/home/runner/work/_temp/git-credentials-898703b1-ba4c-4462-8a70-9df125d02e97.config
/home/runner/work/_temp/git-credentials-898703b1-ba4c-4462-8a70-9df125d02e97.config
/github/runner_temp/git-credentials-898703b1-ba4c-4462-8a70-9df125d02e97.config
/github/runner_temp/git-credentials-898703b1-ba4c-4462-8a70-9df125d02e97.config
Removing credentials config '/home/runner/work/_temp/git-credentials-898703b1-ba4c-4462-8a70-9df125d02e97.config'
build_pages: 18 pages, 86 assets -> _pages
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
