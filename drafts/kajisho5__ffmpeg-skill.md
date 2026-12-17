<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 17424 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("pages", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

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

### release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/50088057287 — dark (conclusion: `failure`), 2026-12-17 15:25 UTC
- Dark since: 2026-12-17 15:25 UTC (first run of the current streak)
- Job / step: `release` → `Fail the job when the plugin branch was not published`
- Likely cause: the plugin branch was not updated for this release (see the 'Publish the plugin branch' step); npm and the GitHub Release are unaffected. Run .github/scripts/publish_plugin_branch.sh from the release commit to publish it.

<details><summary>End of the job log</summary>

```
yarn: 1.22.22
plugin commit d6cb56d51defa03889cc9cbd4cf713c0225c7092 (tree 49f10d97077b1a9a32ada7e629a5e5e81f4ce03f) for 4.40.23
remote: fatal error in commit_refs_rules
To https://github.com/kajisho5/ffmpeg-skill
 ! [remote rejected]   d6cb56d51defa03889cc9cbd4cf713c0225c7092 -> plugin (fatal error in commit_refs_rules
)
error: failed to push some refs to 'https://github.com/kajisho5/ffmpeg-skill'
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
