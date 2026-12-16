<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233475 · **Generated:** 2026-12-16T12:38:08.964Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-test", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49793957093 — dark (conclusion: `failure`), 2026-12-16 12:13 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …

<details><summary>End of the job log</summary>

```
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:611
Line |
 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …
     |        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Web bundle size budget exceeded: app_bg.wasm raw size 33.51 MiB
     | (35,141,534 B) exceeded WASM_BUDGET_RAW_MB=33.50 MiB; app_bg.wasm.br
     | size 10.09 MiB (10,576,591 B) exceeded WASM_BUDGET_BR_MB=10.00 MiB
##[error]Process completed with exit code 1.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49735020157 — dark (conclusion: `failure`), 2026-12-16 06:27 UTC
- Dark since: 2026-12-16 06:27 UTC (first run of the current streak)
- Job / step: `build-desktop-macos / build (arm64)` → `Build unsigned macOS desktop`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
  cargo:rerun-if-env-changed=OPENCODE_RUNE_BUNDLE_ASSETS
  cargo:rerun-if-env-changed=OPENCODE_RUNE_BUNDLE_I18N
  cargo:rustc-cfg=bundle_assets
  cargo:rerun-if-changed=locales
  --- stderr
  Error: Custom { kind: InvalidData, error: "unexpected file in generated i18n dir: manifest.json" }
warning: build failed, waiting for other jobs to finish...
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
