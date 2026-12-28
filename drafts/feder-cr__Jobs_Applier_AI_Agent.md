<!-- dark-draft: feder-cr/Jobs_Applier_AI_Agent -->
<!-- draft-state: ready -->
# Upstream issue draft: feder-cr/Jobs_Applier_AI_Agent

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/feder-cr/Jobs_Applier_AI_Agent/issues/new
- **Stars:** 32958 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/feder-cr/Jobs_Applier_AI_Agent/actions/runs/52193938748 — dark (conclusion: `failure`), 2026-12-28 00:18 UTC
- Dark since: 2026-12-28 00:18 UTC (first run of the current streak)
- Job / step: `aihawk-windows-arm64.exe` → `Run cargo build --locked --release --target aarch64-pc-windows-msvc -p aihawk`
- Likely cause: The strategy configuration was canceled because "build.aihawk-linux-x64_ubuntu-2" failed

<details><summary>End of the job log</summary>

```
   Compiling jsonwebtoken v12.0.0
   Compiling tokio-rustls v0.26.6
   Compiling rustls-platform-verifier v0.7.1
   Compiling hyper-rustls v0.27.11
   Compiling reqwest v0.13.5
   Compiling client v0.1.0 (D:\a\Jobs_Applier_AI_Agent\Jobs_Applier_AI_Agent\crates\client)
   Compiling aihawk v1.1.0 (D:\a\Jobs_Applier_AI_Agent\Jobs_Applier_AI_Agent\apps\terminal)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Jobs_Applier_AI_Agent!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
