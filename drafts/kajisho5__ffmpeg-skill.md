<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 14224 · **Generated:** 2026-12-04T18:40:59.978Z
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

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47289431130 — dark (conclusion: `cancelled`), 2026-12-04 07:28 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/jekyll-build-pages@44a6e6beabd48582f863aeeb6cb2151cc1716697`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
           Writing: /github/workspace/_site/readme.html
           Writing: /github/workspace/_site/docs/roadmap.html
           Writing: /github/workspace/_site/docs/use-cases/two-cameras.html
           Writing: /github/workspace/_site/docs/use-cases/vertical-short.html
           Writing: /github/workspace/_site/assets/css/style.css
                    done in 2.573 seconds.
 Auto-regeneration: disabled. Use --watch to enable.
##[error]The operation was canceled.
```

</details>

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47289431292 — dark (conclusion: `failure`), 2026-12-04 07:28 UTC
- Dark since: 2026-12-04 07:28 UTC (first run of the current streak)
- Job / step: `test (macos-latest, py3.10, 3/3)` → `Run python tests/run_parallel.py --part 3/3 --first git:HEAD^1`
- Likely cause: 547 tests, 7 modules in 7 processes, 3 at a time, 1419s wall; FAILED: test_delivery[2/2]

<details><summary>End of the job log</summary>

```
FAILED (failures=1)
skipped: 3 test(s), and 1 whole class(es) whose tests did not run, 4 reason(s)
    1  DejaVu Sans is not installed
    1  setUpClass (test_picture.FontsDir545Tests), every test in it: needs DejaVu Sans
    1  the refusal is Windows only
    1  this FFmpeg carries the side data into ProRes
547 tests, 7 modules in 7 processes, 3 at a time, 1419s wall; FAILED: test_delivery[2/2]
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
