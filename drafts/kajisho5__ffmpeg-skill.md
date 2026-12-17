<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 17380 · **Generated:** 2026-12-17T12:38:58.365Z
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

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50048616689 — dark (conclusion: `cancelled`), 2026-12-17 12:04 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `deploy`
- Likely cause: Canceling since a higher priority waiting request for pages exists

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50046599817 — dark (conclusion: `cancelled`), 2026-12-17 11:53 UTC
- Dark since: 2026-12-17 08:16 UTC (first run of the current streak)
- Job / step: `test (debian-trixie container, py3.13, ffmpeg 7.1 apt, 1/3)` → `Run python3 tests/run_parallel.py --part 1/3 --first git:HEAD^1`
- Likely cause: Canceling since a higher priority waiting request for tests-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 17138
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is 97af8e028552ee5e75a1658f5fce695dd32e5d1edcc3c8e53dd7f62401ecd033
Finalizing artifact upload
Artifact ffmpeg-listings-debian-trixie-ffmpeg7-1 successfully finalized. Artifact ID 17112595226
Artifact ffmpeg-listings-debian-trixie-ffmpeg7-1 has been successfully uploaded! Final size is 17138 bytes. Artifact ID is 17112595226
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50046599817/artifacts/17112595226
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
