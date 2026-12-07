<!-- dark-draft: clash-verge-rev/clash-verge-rev -->
<!-- draft-state: ready -->
# Upstream issue draft: clash-verge-rev/clash-verge-rev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/clash-verge-rev/clash-verge-rev/issues/new
- **Stars:** 162838 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Auto Build" workflow failing on dev since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Auto Build** workflow (`.github/workflows/autobuild.yml`) on `dev` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/clash-verge-rev/clash-verge-rev/actions/runs/47707435113 — dark (conclusion: `failure`), 2026-12-06 22:01 UTC
- Dark since: 2026-12-03 10:01 UTC (first run of the current streak)
- Job / step: `Autobuild ARM Linux (ubuntu-22.04, armv7-unknown-linux-gnueabihf, armhf)` → `Pnpm install and check`
- Likely cause: Error: clash_verge_service_ipc dependency must declare an inline version

<details><summary>End of the job log</summary>

```
          ^
Error: clash_verge_service_ipc dependency must declare an inline version
    at resolveServiceRelease (file:///home/runner/work/clash-verge-rev/clash-verge-rev/scripts/service-release.mjs:10:11)
    at Object.resolveServiceBundle [as func] (file:///home/runner/work/clash-verge-rev/clash-verge-rev/scripts/prebuild.mjs:623:40)
    at async runTask (file:///home/runner/work/clash-verge-rev/clash-verge-rev/scripts/prebuild.mjs:787:7)
Node.js v26.14.0
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining clash-verge-rev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
