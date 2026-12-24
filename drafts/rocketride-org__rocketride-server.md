<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19805 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "Docs" workflow getting cancelled on develop since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Docs** workflow (`.github/workflows/docs.yml`) on `develop` has been getting cancelled since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/51475071183 — dark (conclusion: `cancelled`), 2026-12-24 00:39 UTC
- Dark since: 2026-12-24 00:39 UTC (first run of the current streak)
- Job / step: `Build documentation` → `Build docs`
- Likely cause: Canceling since a higher priority waiting request for docs exists

<details><summary>End of the job log</summary>

```
[STARTED] docs:compile
[OUTPUT] [INFO] [en] Creating an optimized production build...
[OUTPUT] Warn: `docsDir` doesn't exist: "/home/runner/work/rocketride-server/rocketride-server/docs/docusaurus/docs".
[OUTPUT] Warn: `blogDir` doesn't exist: "/home/runner/work/rocketride-server/rocketride-server/docs/docusaurus/blog".
[OUTPUT] [WARNING] Cannot infer the update date for some files, as they are not tracked by git.
[OUTPUT] [info] [webpackbar] Compiling Client
[OUTPUT] [info] [webpackbar] Compiling Server
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
