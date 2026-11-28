<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 12231 · **Generated:** 2026-11-28T18:36:47.612Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("pages", "tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46167961680 — dark (conclusion: `cancelled`), 2026-11-28 16:58 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `deploy`
- Likely cause: run cancelled in job "deploy"

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46167961666 — dark (conclusion: `failure`), 2026-11-28 16:58 UTC
- Dark since: 2026-11-28 12:25 UTC (first run of the current streak)
- Job / step: `test (debian-trixie container, py3.13, ffmpeg 7.1 apt, 1/3)` → `Run python3 tests/run_parallel.py --part 1/3`
- Likely cause: 885 tests, 5 modules in 6 processes, 4 at a time, 2108s wall; FAILED: test_guards

<details><summary>End of the job log</summary>

```
    1  this FFmpeg reads the fixture's matrix as 'gbr', not None
    1  this ffmpeg's drawtext does not draw a box at a line break
    1  this machine has no font covering hi
    1  this machine has no font covering ja
    1  this machine has no font covering ko
    1  this machine has no font covering th
885 tests, 5 modules in 6 processes, 4 at a time, 2108s wall; FAILED: test_guards
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
