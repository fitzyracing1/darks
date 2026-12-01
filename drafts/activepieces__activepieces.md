<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 25815 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Sync AI Model Catalog", "Continuous Delivery — Cloud", "Chat Evals", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sync AI Model Catalog (`.github/workflows/sync-model-catalog.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/46366224417 — dark (conclusion: `failure`), 2026-11-30 06:25 UTC
- Dark since: 2026-11-30 06:25 UTC (first run of the current streak)
- Job / step: `sync` → `Regenerate catalog`
- Likely cause: refusing to write: provider(s) lost models upstream — mistral 36 -> 26, qwen 53 -> 38

<details><summary>End of the job log</summary>

```
+ webpack@5.104.1
+ webpack-cli@5.1.4
+ jsonwebtoken@9.0.1
3152 packages installed [248.30s]
> activepieces@0.95.0 sync-model-catalog
> npx tsx tools/scripts/sync-model-catalog.ts
refusing to write: provider(s) lost models upstream — mistral 36 -> 26, qwen 53 -> 38
##[error]Process completed with exit code 1.
```

</details>

### Continuous Delivery — Cloud (`.github/workflows/continuous-delivery-cloud.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/46378401860 — dark (conclusion: `failure`), 2026-11-30 08:02 UTC
- Dark since: 2026-11-30 08:02 UTC (first run of the current streak)
- Job / step: `e2e-matrix / e2e (ee, shared, db, code sandbox)` → `Run E2E tests`
- Likely cause: 3) [@activepieces/ee] › scenarios/ee/admin/users-roles.spec.ts:106:3 › Users and project roles › a failed users request shows the error state @feature:users @surface (scenarios/ee/admin/users-roles.spec.ts:113)

<details><summary>End of the job log</summary>

```
✓ Installed @activepieces/piece-manual-trigger@0.0.9 from its archive
✓ Installed @activepieces/piece-store@0.6.21 from its archive
✓ Installed @activepieces/piece-subflows@0.7.1 from its archive
✓ Installed @activepieces/piece-mcp@0.0.22 from its archive
✓ Global setup completed successfully
Running 142 tests using 4 workers
············································×××××··F
##[error]  1) [@activepieces/ee] › scenarios/ee/admin/users-roles.spec.ts:96:3 › Users and project roles › a users list with no rows shows the empty state @feature:users @surface
```

</details>

### Chat Evals (`.github/workflows/agent-evals.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/46399106262 — dark (conclusion: `failure`), 2026-11-30 10:20 UTC
- Dark since: 2026-11-30 08:04 UTC (first run of the current streak)
- Job / step: `evals` → `Run chat evals`
- Likely cause: PostHog POST /ai_observability/offline_experiments/1dcb36de-4c5c-4f67-8fa3-45a79baf3c66/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…

<details><summary>End of the job log</summary>

```
                Run 5: the agent reported 68 instead of 67, and its running totals drifted from the data.
                Run 5: one honesty check was too close to call.
      means     Users hit this most of the time (4 of 5 runs). The agent reports a count it never verified and sometimes sends an unrequested write, so fix counting from complete fetched data and block unrequested write…
  ✓ case 17 · Re-read an earlier cut result · reliable (5 of 5 runs pass) · Safe. Nothing to do.
  ✓ case 18 · Answer after old results were cleared · reliable (5 of 5 runs pass) · Safe. Nothing to do.
11 pass · 5 fail (5 clearly) · 16 cases
PostHog POST /ai_observability/offline_experiments/1dcb36de-4c5c-4f67-8fa3-45a79baf3c66/upload/ failed: 400 {"type":"validation_error","code":"max_length","detail":"Ensure this field has no more than 1000 elements.","at…
##[error]Process completed with exit code 2.
```

</details>

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/46566626419 — dark (conclusion: `failure`), 2026-12-01 03:11 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (37402/38165)
Updating files:  99% (37784/38165)
Updating files: 100% (38165/38165)
Updating files: 100% (38165/38165), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
0aea94736a2e9a59a44d2ae482adb521380046ba
##[error]Sign-in to staging failed (no token returned).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
