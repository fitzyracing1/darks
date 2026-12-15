<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 26119 · **Generated:** 2026-12-15T18:42:40.101Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Release Pieces (`.github/workflows/release-pieces.yml`): [issue #16721](https://github.com/activepieces/activepieces/issues/16721) "Release Pieces: wait for the npm tarball before inserting piece metadata"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("DAST (ZAP) — Staging", "Sync AI Model Catalog", "Continuous Delivery — Staging")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/49452745907 — dark (conclusion: `failure`), 2026-12-15 03:09 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (38122/38900)
Updating files:  99% (38511/38900)
Updating files: 100% (38900/38900)
Updating files: 100% (38900/38900), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
d72cd7c73b2a2fc6bfb3bc8f339f57190e68290c
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Sync AI Model Catalog (`.github/workflows/sync-model-catalog.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/49227294624 — dark (conclusion: `failure`), 2026-12-14 06:28 UTC
- Dark since: 2026-12-14 06:28 UTC (first run of the current streak)
- Job / step: `sync` → `Regenerate catalog`
- Likely cause: refusing to write: provider(s) lost models upstream — nvidia 43 -> 32

<details><summary>End of the job log</summary>

```
+ webpack@5.104.1
+ webpack-cli@5.1.4
+ jsonwebtoken@9.0.1
3122 packages installed [176.78s]
> activepieces@0.95.0 sync-model-catalog
> npx tsx tools/scripts/sync-model-catalog.ts
refusing to write: provider(s) lost models upstream — nvidia 43 -> 32
##[error]Process completed with exit code 1.
```

</details>

### Continuous Delivery — Staging (`.github/workflows/continuous-delivery-stg.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/49615517901 — dark (conclusion: `cancelled`), 2026-12-15 18:29 UTC
- Dark since: 2026-12-15 18:28 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
