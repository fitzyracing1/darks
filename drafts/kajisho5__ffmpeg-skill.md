<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 19700 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "tests" workflow failing on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **tests** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/53009508293 — dark (conclusion: `failure`), 2026-12-31 17:35 UTC
- Dark since: 2026-12-31 17:35 UTC (first run of the current streak)
- Job / step: `compare (3)` → `Run python3 .github/scripts/once.py run compare`
- Likely cause: same  verify @full.mp4 --quick --timeout 0.01

<details><summary>End of the job log</summary>

```
same  verify @tone.wav --quick --plan OUT.json
same  verify @tone.wav --quick --fast
same  verify @u8.wav --quick
same  verify @tone.wav --quick --out TEXT.mp4/x
same  verify @tone.wav --quick --out . --no-overwrite COPYTO:tone.wav:tone_cut.mp4
  verify: 65 of 65 cases agree
1398 of 1399 cases agree
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
