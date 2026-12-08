<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15982 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("monitor-slack-link", "UI Browser Tests", "SonarCloud UI Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48001086987 — dark (conclusion: `failure`), 2026-12-08 06:18 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29734/30034)
Updating files: 100% (30034/30034)
Updating files: 100% (30034/30034), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
2fd492dbba29b4464916db93b7b849ee3258624d
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47998907600 — dark (conclusion: `failure`), 2026-12-08 06:02 UTC
- Dark since: 2026-12-07 18:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Fail if tests failed`
- Likely cause: Tests  2 failed | 670 passed | 19 skipped (691)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.96% ( 50195/93008 )
Branches     : 36.11% ( 20950/58008 )
Functions    : 44.31% ( 11896/26845 )
Lines        : 54.32% ( 49222/90608 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud UI Nightly (`.github/workflows/ui-sonarcloud-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47975751437 — dark (conclusion: `failure`), 2026-12-08 03:03 UTC
- Dark since: 2026-12-08 03:03 UTC (first run of the current streak)
- Job / step: `Coverage + Sonar` → `Run Browser Test Coverage`
- Likely cause: AssertionError: expected <div …(2)>…(1)</div> to be null (openmetadata-ui/src/main/resources/ui/src/test/browser/tags/TagAssetsPanel.browser.test.tsx:83)

<details><summary>End of the job log</summary>

```
     84|     expect(
     85|       tagServer.searches.some(
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[4/6]⎯
 Test Files  3 failed | 374 passed (377)
      Tests  6 failed | 2876 passed | 171 skipped (3053)
   Start at  03:21:49
   Duration  5240.49s (transform 0ms, setup 40.98s, import 122.43s, tests 11978.45s, environment 0ms)
##[error]VitestBrowserElementError: Cannot find element with locator: getByRole('link', { name: 'pw_pipeline', exact: true })
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
