<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 14745 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("pages", "release", "tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47724788007 — dark (conclusion: `cancelled`), 2026-12-07 00:47 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `deploy`
- Likely cause: Canceling since a higher priority waiting request for pages exists

### release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47724788045 — dark (conclusion: `failure`), 2026-12-07 00:47 UTC
- Dark since: 2026-12-05 21:38 UTC (first run of the current streak)
- Job / step: `release` → `Publish to npm`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-07T00_48_29_752Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error 404 Not Found - PUT https://registry.npmjs.org/ffmpeg-skill - Not found
npm error 404
npm error 404  'ffmpeg-skill@4.40.10' is not in this registry.
npm error 404
npm error 404 Note that you can also install from a
npm error 404 tarball, folder, http url, or git url.
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-07T00_48_29_752Z-debug-0.log
##[error]Process completed with exit code 1.
```

</details>

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47723733571 — dark (conclusion: `cancelled`), 2026-12-07 00:38 UTC
- Dark since: 2026-12-07 00:38 UTC (first run of the current streak)
- Job / step: `test (debian-trixie container, py3.13, ffmpeg 7.1 apt, 1/3)` → `Run python3 tests/run_parallel.py --part 1/3 --first git:HEAD^1`
- Likely cause: Canceling since a higher priority waiting request for tests-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 17137
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is 4d7ac1e0e524b4e96cc0d85f0c6948b03fa69348d175ae419aad6f0e9e8c9ea9
Finalizing artifact upload
Artifact ffmpeg-listings-debian-trixie-ffmpeg7-1 successfully finalized. Artifact ID 16019055167
Artifact ffmpeg-listings-debian-trixie-ffmpeg7-1 has been successfully uploaded! Final size is 17137 bytes. Artifact ID is 16019055167
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/47723733571/artifacts/16019055167
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
