<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 12656 · **Generated:** 2026-11-30T00:57:41.669Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46327381715 — dark (conclusion: `cancelled`), 2026-11-30 00:11 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 31670520
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is f74a94258f870977317f653c5cc92ee744ade25af7bd214dd6e5029d84ca4511
Finalizing artifact upload
Artifact github-pages successfully finalized. Artifact ID 15336518125
Artifact github-pages has been successfully uploaded! Final size is 31670520 bytes. Artifact ID is 15336518125
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46327381715/artifacts/15336518125
##[end-action id=__actions_upload-pages-artifact.upload-artifact;outcome=success;conclusion=success;duration_ms=1889]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
