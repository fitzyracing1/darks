<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 15763 · **Generated:** 2026-12-11T01:00:55.349Z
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

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/48614275916 — dark (conclusion: `failure`), 2026-12-10 18:16 UTC
- Dark since: 2026-12-10 18:16 UTC (first run of the current streak)
- Job / step: `test (windows-latest, py3.10, 1/3)` → `Run python tests/run_parallel.py --part 1/3 --first git:HEAD^1`
- Likely cause: 1096 tests, 6 modules in 7 processes, 4 at a time, 1485s wall; FAILED: test_guards

<details><summary>End of the job log</summary>

```
    1  the ffmpeg wrapper is a #!/bin/sh shim on a POSIX-only PATH
    1  the hung ffmpeg is a #!/bin/sh shim on a POSIX-only PATH
    1  the hung ffmpeg is a #!/bin/sh shim on a POSIX-only PATH; the deadline logic itself is platform-neutral
    1  the logging stand-ins for ffmpeg and ffprobe are POSIX scripts
    1  the try: line is quoted for cmd.exe there, which shlex does not read
    1  this ffmpeg's drawtext does not draw a box at a line break
1096 tests, 6 modules in 7 processes, 4 at a time, 1485s wall; FAILED: test_guards
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
