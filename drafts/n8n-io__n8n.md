<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213088 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Security: Sync from Public", "CI: Master (Build, Test, Lint)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47332745526 — dark (conclusion: `skipped`), 2026-12-04 12:16 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### CI: Master (Build, Test, Lint) (`.github/workflows/ci-master.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47332944467 — dark (conclusion: `failure`), 2026-12-04 12:17 UTC
- Dark since: 2026-12-04 12:17 UTC (first run of the current streak)
- Job / step: `Unit tests / Frontend (3/4)` → `Test`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /usr/local/bin/pnpm run test --shard=3/4 exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/features/settings/sso/views/SettingsAuthenticationView.test.ts (7 tests) 193ms
 ✓ src/features/execution/logs/composables/useLogsSelection.test.ts (2 tests) 85ms
 ✓ src/app/__tests__/modal-definition.test.ts (3 tests) 34ms
 ✓ src/features/agents/components/skillVersions/SkillVersionTimeline.test.ts (6 tests) 224ms
 ✓ src/features/ai/shared/composables/useWizardNavigation.test.ts (13 tests) 7ms
 ✓ src/features/shared/nodeCreator/composables/useViewStacks.test.ts (4 tests) 28ms
 ✓ src/app/composables/useBeforeUnload.test.ts (6 tests) 45ms
##[error]command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /usr/local/bin/pnpm run test --shard=3/4 exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
