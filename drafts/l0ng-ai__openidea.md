<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13867 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Language smoke", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48488156410 — dark (conclusion: `cancelled`), 2026-12-10 06:32 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48488016660 — dark (conclusion: `cancelled`), 2026-12-10 06:31 UTC
- Dark since: 2026-12-09 05:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48371452610 — dark (conclusion: `failure`), 2026-12-09 18:14 UTC
- Dark since: 2026-12-09 18:14 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (Linux arm64)` → `Bundle and sign`
- Likely cause: No artifacts were found.

<details><summary>End of the job log</summary>

```
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/deb/open-idea-mobile_0.1.60-nightly.20261209_arm64.deb.sig
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/rpm/open-idea-mobile-0.1.60-nightly.20261209-1.aarch64.rpm
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/rpm/open-idea-mobile-0.1.60-nightly.20261209-1.aarch64.rpm.sig
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/appimage/open-idea-mobile_0.1.60-nightly.20261209_aarch64.AppImage
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/appimage/open-idea-mobile_0.1.60-nightly.20261209_aarch64.AppImage.sig
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/appimage/open-idea-mobile_0.1.60-nightly.20261209_aarch64.AppImage.tar.gz
/home/runner/work/openidea/openidea/target/aarch64-unknown-linux-gnu/release/bundle/appimage/open-idea-mobile_0.1.60-nightly.20261209_aarch64.AppImage.tar.gz.sig
##[error]No artifacts were found.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
