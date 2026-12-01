<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 11097 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Nightly", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46646729116 — dark (conclusion: `cancelled`), 2026-12-01 12:30 UTC
- Dark since: 2026-11-29 04:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46607081439 — dark (conclusion: `failure`), 2026-12-01 08:27 UTC
- Dark since: 2026-12-01 08:27 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (Linux x64)` → `Build (signed)`
- Likely cause: Command "pnpm ["tauri","build","--target","x86_64-unknown-linux-gnu"]" failed with exit code 1

<details><summary>End of the job log</summary>

```
        Info Patching /home/runner/work/openidea/openidea/target/x86_64-unknown-linux-gnu/release/openidea with bundle type information: deb
    Bundling OpenIDEA_0.1.57-nightly.20261201_amd64.deb (/home/runner/work/openidea/openidea/target/x86_64-unknown-linux-gnu/release/bundle/deb/OpenIDEA_0.1.57-nightly.20261201_amd64.deb)
        Info Patching /home/runner/work/openidea/openidea/target/x86_64-unknown-linux-gnu/release/openidea with bundle type information: rpm
    Bundling OpenIDEA-0.1.57-nightly.20261201-1.x86_64.rpm (/home/runner/work/openidea/openidea/target/x86_64-unknown-linux-gnu/release/bundle/rpm/OpenIDEA-0.1.57-nightly.20261201-1.x86_64.rpm)
failed to bundle project: invalid version "0.1.57-nightly.20261201": contains invalid character (allowed: alphanumeric, '.', '_', '+', '%', '{', '}', '~', '^')
       Error failed to bundle project: invalid version "0.1.57-nightly.20261201": contains invalid character (allowed: alphanumeric, '.', '_', '+', '%', '{', '}', '~', '^')
[ELIFECYCLE] Command failed with exit code 1.
##[error]Command "pnpm ["tauri","build","--target","x86_64-unknown-linux-gnu"]" failed with exit code 1
```

</details>

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46646259806 — dark (conclusion: `cancelled`), 2026-12-01 12:27 UTC
- Dark since: 2026-12-01 12:27 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
