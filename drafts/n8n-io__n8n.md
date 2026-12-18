<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214485 · **Generated:** 2026-12-18T00:47:50.478Z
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

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50192275087 — dark (conclusion: `skipped`), 2026-12-18 00:26 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### CI: Master (Build, Test, Lint) (`.github/workflows/ci-master.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50187227163 — dark (conclusion: `failure`), 2026-12-17 23:53 UTC
- Dark since: 2026-12-17 12:00 UTC (first run of the current streak)
- Job / step: `Unit tests / CLI Integration Tests (2/3)` → `Test Integration (cli, scoped)`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/cli) /usr/local/bin/pnpm run test:integration exited (1)

<details><summary>End of the job log</summary>

```
 ✓ test/integration/promotion-review-inbox.test.ts (34 tests) 9172ms
   ✓ Promotion reviews in the Inbox (34)
     ✓ syncs from any tab, keeps reviews GitLab did not answer for, closes reviews without a GitLab environment, and ignores a merge request from another branch 312ms
     ✓ pages with the Inbox cursor and reads only the next batch from GitLab 321ms
     ✓ shows a project admin and a custom reviewer role only the reviews of their projects, also through a key, keeps instance reviews with instance admins, and shows none on environments v1 656ms
     ✓ approve and merge (13)
       ✓ lets a project admin approve and merge the head they saw, names them in a note, and closes the review 341ms
##[error]command (/home/runner/_work/n8n/n8n/packages/cli) /usr/local/bin/pnpm run test:integration exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
