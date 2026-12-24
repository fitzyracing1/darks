<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 18629 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("pages", "tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/51011749967 — dark (conclusion: `cancelled`), 2026-12-22 08:33 UTC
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
                    done in 2.91 seconds.
 Auto-regeneration: disabled. Use --watch to enable.
##[error]The operation was canceled.
```

</details>

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/51011749862 — dark (conclusion: `cancelled`), 2026-12-22 08:33 UTC
- Dark since: 2026-12-22 08:33 UTC (first run of the current streak)
- Job / step: `test (ubuntu-latest, py3.13, 3/3)` → `Run python tests/run_parallel.py --part 3/3 --first git:HEAD^1`
- Likely cause: The run was canceled by @kajisho5.

<details><summary>End of the job log</summary>

```
OK
===== test_accel: OK in 49s () =====
OK (skipped=6)
===== test_picture[1/4]: OK in 627s () =====
OK (skipped=6)
===== test_picture[4/4]: OK in 609s () =====
OK (skipped=2)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
