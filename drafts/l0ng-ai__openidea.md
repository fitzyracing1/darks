<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13991 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48669454447 — dark (conclusion: `cancelled`), 2026-12-10 23:08 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48613946755 — dark (conclusion: `failure`), 2026-12-10 18:15 UTC
- Dark since: 2026-12-09 18:14 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (Windows arm64)` → `Bundle and sign`
- Likely cause: No artifacts were found.

<details><summary>End of the job log</summary>

```
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\msi\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64_en-US.msi.sig
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\msi\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64_en-US.msi.zip
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\msi\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64_en-US.msi.zip.sig
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\nsis\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64-setup.exe
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\nsis\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64-setup.exe.sig
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\nsis\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64-setup.nsis.zip
D:\a\openidea\openidea\target\aarch64-pc-windows-msvc\release\bundle\nsis\OpenIDEA Mobile_0.1.60-nightly.20261210_arm64-setup.nsis.zip.sig
##[error]No artifacts were found.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
