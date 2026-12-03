<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 13793 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46720439318 — dark (conclusion: `cancelled`), 2026-12-01 18:55 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
Uploaded bytes 31675671
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact is d423087fdb9b018cf7bb3937923df399dff493b350f0216161f4cc6df1c46010
Finalizing artifact upload
Artifact github-pages successfully finalized. Artifact ID 15525818375
Artifact github-pages has been successfully uploaded! Final size is 31675671 bytes. Artifact ID is 15525818375
Artifact download URL: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46720439318/artifacts/15525818375
##[end-action id=__actions_upload-pages-artifact.upload-artifact;outcome=success;conclusion=success;duration_ms=2250]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
