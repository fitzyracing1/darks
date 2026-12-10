<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 162738 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Build and Push API & Web" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Build and Push API & Web** workflow (`.github/workflows/build-push.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/48439296462 — dark (conclusion: `failure`), 2026-12-10 00:23 UTC
- Dark since: 2026-12-10 00:17 UTC (first run of the current streak)
- Job / step: `build (build-api-arm64, DIFY_API_IMAGE_NAME, api, {{defaultContext}}, api/Dockerfile, linux/arm64...` → `Build Docker image`
- Likely cause: The strategy configuration was canceled because "build.build-agent-local-sandbox" failed

<details><summary>End of the job log</summary>

```
stderr:
fatal: Unable to create '/b/runc-stargz/snapshots/snapshotter/snapshots/57254/fs/index.lock': File exists.
Another git process seems to be running in this repository, e.g.
an editor opened by 'git commit'. Please make sure all processes
are terminated then try again. If it still fails, a git process
may have crashed in this repository earlier:
remove the file manually to continue.
##[error]failed with: remove the file manually to continue.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
