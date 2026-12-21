<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 16051 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI", "Language smoke", "Refresh docs plugin catalog", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50745191681 — dark (conclusion: `cancelled`), 2026-12-21 06:43 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50745191624 — dark (conclusion: `cancelled`), 2026-12-21 06:43 UTC
- Dark since: 2026-12-21 00:37 UTC (first run of the current streak)
- Likely cause: run cancelled

### Refresh docs plugin catalog (`.github/workflows/docs-plugin-catalog.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50728225761 — dark (conclusion: `failure`), 2026-12-21 04:27 UTC
- Dark since: 2026-12-21 04:27 UTC (first run of the current streak)
- Job / step: `publish` → `Open or update the catalog PR`
- Likely cause: - plugin-catalog (ID: 17407624960, Size: 288916, Expected Digest: sha256:1be196f0c96ecfb30446eb974439ad9733bbf95c0b4acce401470ac4c0e6535d)

<details><summary>End of the job log</summary>

```
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
From https://github.com/l0ng-ai/openidea
 * branch                main       -> FETCH_HEAD
   ce0803e92..8429eced7  main       -> origin/main
The base branch advanced during generation. Rerun the workflow.
##[error]Process completed with exit code 1.
```

</details>

### Plugin index (`.github/workflows/plugins-index.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50744597523 — dark (conclusion: `cancelled`), 2026-12-21 06:38 UTC
- Dark since: 2026-12-21 06:38 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
