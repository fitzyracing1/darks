<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 17599 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "pages" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **pages** workflow (`.github/workflows/pages.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50088057258 — dark (conclusion: `cancelled`), 2026-12-17 15:25 UTC
- Dark since: 2026-12-03 13:19 UTC (first run of the current streak)
- Job / step: `deploy` → `Run actions/deploy-pages@368f82528645a54fb793d4d04e342629a3f51346`
- Likely cause: Canceling since a higher priority waiting request for pages exists

<details><summary>End of the job log</summary>

```
	"oidc_token": "***"
}
Created deployment for 032b8e4da36288bd931f201c35d798b832a8e84b, ID: 032b8e4da36288bd931f201c35d798b832a8e84b
Getting Pages deployment status...
Current status: syncing_files
Canceling Pages deployment...
Canceled deployment with ID 032b8e4da36288bd931f201c35d798b832a8e84b
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
