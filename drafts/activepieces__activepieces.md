<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 25962 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("DAST (ZAP) — Staging", "Sync AI Model Catalog", "Release Self-Hosted")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47976315336 — dark (conclusion: `failure`), 2026-12-08 03:07 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (37530/38295)
Updating files:  99% (37913/38295)
Updating files: 100% (38295/38295)
Updating files: 100% (38295/38295), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
6ca2e085901c7193666a799147d7460aeea4b968
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Sync AI Model Catalog (`.github/workflows/sync-model-catalog.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47763541447 — dark (conclusion: `failure`), 2026-12-07 06:24 UTC
- Dark since: 2026-12-07 06:24 UTC (first run of the current streak)
- Job / step: `sync` → `Regenerate catalog`
- Likely cause: refusing to write: provider(s) lost models upstream — nvidia 43 -> 31

<details><summary>End of the job log</summary>

```
+ webpack@5.104.1
+ webpack-cli@5.1.4
+ jsonwebtoken@9.0.1
3122 packages installed [152.03s]
> activepieces@0.95.0 sync-model-catalog
> npx tsx tools/scripts/sync-model-catalog.ts
refusing to write: provider(s) lost models upstream — nvidia 43 -> 31
##[error]Process completed with exit code 1.
```

</details>

### Release Self-Hosted (`.github/workflows/release-self-hosted.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47999988178 — dark (conclusion: `failure`), 2026-12-08 06:10 UTC
- Dark since: 2026-12-08 06:10 UTC (first run of the current streak)
- Job / step: `cut` → `Read the Cloud deploy history`
- Likely cause: the response contains terminal escape sequences; pass --allow-escape-sequences to output it anyway

<details><summary>End of the job log</summary>

```
 * [new ref]         6ca2e085901c7193666a799147d7460aeea4b968 -> origin/main
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
6ca2e085901c7193666a799147d7460aeea4b968
Prepare all required actions
##[start-action display=Run TAG_RE='[0-9%5D+\.[0-9%5D+\.[0-9%5D+\.[a-f0-9%5D{40}\.(beta|pick)';id=history.pick]
the response contains terminal escape sequences; pass --allow-escape-sequences to output it anyway
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
