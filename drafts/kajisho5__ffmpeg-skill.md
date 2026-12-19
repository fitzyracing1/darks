<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 17812 · **Generated:** 2026-12-19T12:35:44.445Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50486391178 — dark (conclusion: `cancelled`), 2026-12-19 12:17 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 31725179
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is 1dd7561bb943ea74c111cad027d4132330b4578edd0d3f4d0918d3d4a19d18a4
Finalizing artifact upload
Artifact github-pages successfully finalized. Artifact ID 17308334289
Artifact github-pages has been successfully uploaded! Final size is 31725179 bytes. Artifact ID is 17308334289
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50486391178/artifacts/17308334289
##[end-action id=__actions_upload-pages-artifact.upload-artifact;outcome=success;conclusion=success;duration_ms=2189]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
