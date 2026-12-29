<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 19076 · **Generated:** 2026-12-29T12:42:13.188Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow failing on main since 2026-12-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/52512140120 — dark (conclusion: `failure`), 2026-12-29 11:36 UTC
- Dark since: 2026-12-29 11:36 UTC (first run of the current streak)
- Job / step: `programs (linux-arm64, ubuntu-24.04-arm, aarch64-unknown-linux-musl)` → `Run python tests/changed.py --program "$PROGRAM"`
- Likely cause: {"status":"failed","exit_code":2,"error":{"kind":"input","message":"render timing or audio mismatch: expected 75 frames, got Some(75) / 3.000000s, audio Some(2.969)s","operation":"video-editing/takes"}}

<details><summary>End of the job log</summary>

```
      [14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24]
FAIL  spoken takes folder word sync mix inspection and history
      video-editing/takes - --no-overwrite: exit 2, not 0
      {"status":"failed","exit_code":2,"error":{"kind":"input","message":"render timing or audio mismatch: expected 75 frames, got Some(75) / 3.000000s, audio Some(2.969)s","operation":"video-editing/takes"}}
ok    spoken takes preserve music headroom until mastering
ok    spoken takes pack grade export and overlay checks
53 of 57 hold
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
