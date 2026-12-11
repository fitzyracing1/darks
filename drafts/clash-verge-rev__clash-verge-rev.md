<!-- dark-draft: clash-verge-rev/clash-verge-rev -->
<!-- draft-state: ready -->
# Upstream issue draft: clash-verge-rev/clash-verge-rev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/clash-verge-rev/clash-verge-rev/issues/new
- **Stars:** 163804 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Auto Build" workflow failing on dev since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Auto Build** workflow (`.github/workflows/autobuild.yml`) on `dev` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/clash-verge-rev/clash-verge-rev/actions/runs/48759654493 — dark (conclusion: `failure`), 2026-12-11 10:01 UTC
- Dark since: 2026-12-11 10:01 UTC (first run of the current streak)
- Job / step: `Autobuild x86 Windows, MacOS and Linux (macos-latest, aarch64-apple-darwin)` → `Tauri build for Windows-macOS-Linux`
- Likely cause: Command "pnpm ["build","--target","aarch64-apple-darwin"]" failed with exit code 1

<details><summary>End of the job log</summary>

```
     Signing with identity "*** (***)"
Signing with identity "*** (***)"
Signing /Users/runner/work/clash-verge-rev/clash-verge-rev/target/aarch64-apple-darwin/release/bundle/dmg/Clash Verge_2.6.0+autobuild.1211.5b63f17_aarch64.dmg
/Users/runner/work/clash-verge-rev/clash-verge-rev/target/aarch64-apple-darwin/release/bundle/dmg/Clash Verge_2.6.0+autobuild.1211.5b63f17_aarch64.dmg: The timestamp service is not available.
failed to bundle project: failed codesign application: failed to run command codesign: failed to sign app
       Error failed to bundle project: failed codesign application: failed to run command codesign: failed to sign app
[ELIFECYCLE] Command failed with exit code 1.
##[error]Command "pnpm ["build","--target","aarch64-apple-darwin"]" failed with exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining clash-verge-rev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
