<!-- dark-draft: jestjs/jest -->
<!-- draft-state: ready -->
# Upstream issue draft: jestjs/jest

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/jestjs/jest/issues/new
- **Stars:** 45475 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Node Nightly CI (`.github/workflows/nightly.yml`): [issue #16382](https://github.com/jestjs/jest/issues/16382) "Failed build: Node Nightly CI"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Node CI", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Node CI (`.github/workflows/nodejs.yml`)

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/51866138544 — dark (conclusion: `cancelled`), 2026-12-25 23:45 UTC
- Dark since: 2026-12-25 23:26 UTC (first run of the current streak)
- Job / step: `prepare-yarn-cache-macos / Prepare yarn cache for macos-latest` → `Validate cache`
- Likely cause: The run was canceled by @SimenB.

<details><summary>End of the job log</summary>

```
➤ YN0000: ┌ Link step
➤ YN0092: │ ESM support for PnP uses the experimental loader API and is therefore experimental
➤ YN0004: │ core-js@npm:3.52.0 lists build scripts, but all build scripts have been disabled.
➤ YN0007: │ @parcel/watcher@npm:2.6.0 must be built because it never has been before or the last one failed
➤ YN0007: │ esbuild@npm:0.28.2 must be built because it never has been before or the last one failed
➤ YN0000: └ Completed in 5s 611ms
➤ YN0000: · Done with warnings in 6s 643ms
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/jestjs/jest/actions/runs/51866138527 — dark (conclusion: `cancelled`), 2026-12-25 23:45 UTC
- Dark since: 2026-12-25 23:41 UTC (first run of the current streak)
- Job / step: `Create or update the version PR`
- Likely cause: Canceling since a higher priority waiting request for release-version exists

If this is already known or expected, feel free to close. Thanks for maintaining jest!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
