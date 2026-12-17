<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214372 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Security: Sync from Public", "Test: Encryption Rollout")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49941131649 — dark (conclusion: `skipped`), 2026-12-17 00:25 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Encryption Rollout (`.github/workflows/encryption-upgrade-test.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49903776505 — dark (conclusion: `failure`), 2026-12-16 21:01 UTC
- Dark since: 2026-12-16 21:01 UTC (first run of the current streak)
- Job / step: `upgrade cycle (sqlite)` → `Setup and build the image under test`
- Likely cause: ERROR: target runners: failed to solve: failed to fetch oauth token: [redacted] status from GET request to https://auth.docker.io/token?scope=repository%3Alibrary%2Fpython%3Apull&service=registry.docker.io: 401 Unauthor…

<details><summary>End of the job log</summary>

```
  58 |     COPY --from=uv-downloader /usr/local/bin/uv /usr/local/bin/uv
  59 |     WORKDIR /app/task-runner-python
--------------------
ERROR: target runners: failed to solve: failed to fetch oauth token: [redacted] status from GET request to https://auth.docker.io/token?scope=repository%3Alibrary%2Fpython%3Apull&service=registry.docker.io: 401 Unauthor…
[ELIFECYCLE] Command failed with exit code 1.
ℹ Safe-chain: Some package versions were suppressed during package metadata resolution due to minimum package age.
  To disable this check, use: --safe-chain-skip-minimum-package-age
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
