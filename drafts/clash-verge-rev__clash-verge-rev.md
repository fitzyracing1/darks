<!-- dark-draft: clash-verge-rev/clash-verge-rev -->
<!-- draft-state: ready -->
# Upstream issue draft: clash-verge-rev/clash-verge-rev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/clash-verge-rev/clash-verge-rev/issues/new
- **Stars:** 162367 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Auto Build" workflow failing on dev since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Auto Build** workflow (`.github/workflows/autobuild.yml`) on `dev` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/clash-verge-rev/clash-verge-rev/actions/runs/47212994281 — dark (conclusion: `failure`), 2026-12-03 22:01 UTC
- Dark since: 2026-12-03 10:01 UTC (first run of the current streak)
- Job / step: `Autobuild ARM Linux (ubuntu-22.04, aarch64-unknown-linux-gnu, arm64)` → `Tauri Build for Linux`
- Likely cause: Error Found version mismatched Tauri packages. Make sure the NPM package and Rust crate versions are on the same major/minor releases:

<details><summary>End of the job log</summary>

```
tauri-plugin-fs (v2.8.0) : @tauri-apps/plugin-fs (v2.7.1)
tauri-plugin-dialog (v2.9.0) : @tauri-apps/plugin-dialog (v2.8.4)
       Error Found version mismatched Tauri packages. Make sure the NPM package and Rust crate versions are on the same major/minor releases:
tauri-plugin-http (v2.10.0) : @tauri-apps/plugin-http (v2.9.0)
tauri-plugin-fs (v2.8.0) : @tauri-apps/plugin-fs (v2.7.1)
tauri-plugin-dialog (v2.9.0) : @tauri-apps/plugin-dialog (v2.8.4)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining clash-verge-rev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
