<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16024 · **Generated:** 2026-12-12T18:39:36.010Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`): [issue #40476](https://github.com/open-metadata/OpenMetadata/issues/40476) "UI bundle budget: service logos inlined into JS and the query builder reached from global search"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("monitor-slack-link", "Storybook nightly build", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49008552657 — dark (conclusion: `failure`), 2026-12-12 18:13 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29779/30079)
Updating files: 100% (30079/30079)
Updating files: 100% (30079/30079), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
773fe88b448e2f843db02793908527725db32d80
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Storybook nightly build (`.github/workflows/storybook-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48917073672 — dark (conclusion: `failure`), 2026-12-12 02:06 UTC
- Dark since: 2026-12-12 02:06 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  34 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  35 |
  36 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-bf4e019c-8964-4088-b9e2-4331ebeac767/builder-bf4e019c-8964-4088-b9e2-4331ebeac7670/i7z8fgefpfc16nedshwk6hneb
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49007439165 — dark (conclusion: `failure`), 2026-12-12 18:02 UTC
- Dark since: 2026-12-12 18:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 802 passed | 19 skipped (822)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 56.67% ( 58676/103537 )
Branches     : 39.36% ( 25736/65376 )
Functions    : 48.11% ( 14522/30179 )
Lines        : 57% ( 57493/100852 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
