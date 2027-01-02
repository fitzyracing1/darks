<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 216242 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Skipped: upstream already tracking

- Build: Benchmark Image (`.github/workflows/build-benchmark-image.yml`): [issue #49126](https://github.com/n8n-io/n8n/issues/49126) "Benchmark image build fails on every push to master since the pnpm 12.29.0 update"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Security: Sync from Public" workflow not completing (runs skipped) on master since 2026-10-13
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Security: Sync from Public** workflow (`.github/workflows/sec-sync-public-to-private.yml`) on `master` has been not completing (runs skipped) since 2026-10-13. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/53222580080 — dark (conclusion: `skipped`), 2027-01-02 00:24 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
