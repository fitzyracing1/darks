<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 18779 · **Generated:** 2026-12-26T12:37:02.128Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "tests" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **tests** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/51939340820 — dark (conclusion: `failure`), 2026-12-26 11:11 UTC
- Dark since: 2026-12-26 08:16 UTC (first run of the current streak)
- Job / step: `compare (4)` → `Run python3 .github/scripts/once.py run compare`
- Likely cause: 1 of them on a second run, since the first differed: speedramp an odd-sized BT.601 source

<details><summary>End of the job log</summary>

```
same  check a mistyped --platform
same  check an interlaced delivery
same  check --compare non-square with its square copy
same  check @full.mp4 --plan OUT.json
  check: 141 of 141 cases agree
1411 of 1412 cases agree
1 of them on a second run, since the first differed: speedramp an odd-sized BT.601 source
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
