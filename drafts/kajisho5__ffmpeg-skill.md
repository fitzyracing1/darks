<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 12573 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46290294643 — dark (conclusion: `cancelled`), 2026-11-29 17:33 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 31664950
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is da66eb5db7e5a5118e6ccd25360d22dba55f2edff1b92c29f331ed364566fbfa
Finalizing artifact upload
Artifact github-pages successfully finalized. Artifact ID 15321034017
Artifact github-pages has been successfully uploaded! Final size is 31664950 bytes. Artifact ID is 15321034017
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46290294643/artifacts/15321034017
##[end-action id=__actions_upload-pages-artifact.upload-artifact;outcome=success;conclusion=success;duration_ms=3047]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
