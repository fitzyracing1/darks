<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 216282 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Build: Benchmark Image (`.github/workflows/build-benchmark-image.yml`): [issue #49126](https://github.com/n8n-io/n8n/issues/49126) "Benchmark image build fails on every push to master since the pnpm 12.29.0 update"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on master ("Security: Sync from Public", "Security: Sync Bundle Branches", "Test: Benchmark Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/53295698898 — dark (conclusion: `skipped`), 2027-01-02 12:12 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/53240119116 — dark (conclusion: `skipped`), 2027-01-02 03:09 UTC
- Dark since: 2027-01-02 03:09 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/53242623039 — dark (conclusion: `cancelled`), 2027-01-02 03:33 UTC
- Dark since: 2027-01-02 03:33 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
