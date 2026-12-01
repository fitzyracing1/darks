<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32069 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Deploy Docs", "Cache Keepalive", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46573071091 — dark (conclusion: `failure`), 2026-12-01 04:04 UTC
- Dark since: 2026-11-30 14:09 UTC (first run of the current streak)
- Job / step: `build` → `Run cd docs && pnpm install --frozen-lockfile && pnpm build`
- Likely cause: Documentation content verification failed:

<details><summary>End of the job log</summary>

```
# cancelled 0
# skipped 0
# todo 0
# duration_ms 70.544949
Documentation content verification failed:
- databaseSupport.ts: missing connection option cnosdb
 ELIFECYCLE  Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Cache Keepalive (`.github/workflows/cache-keepalive.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46556288650 — dark (conclusion: `cancelled`), 2026-12-01 01:48 UTC
- Dark since: 2026-12-01 01:48 UTC (first run of the current streak)
- Job / step: `rust-test-keepalive`
- Likely cause: The job has exceeded the maximum execution time of 1h0m0s

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46643231441 — dark (conclusion: `failure`), 2026-12-01 12:08 UTC
- Dark since: 2026-12-01 12:08 UTC (first run of the current streak)
- Job / step: `rust-test (workspace)` → `Install mold linker`
- Likely cause: curl: (22) The requested URL returned error: 618

<details><summary>End of the job log</summary>

```
Restarting services...
 systemctl restart php8.3-fpm.service
No containers need to be restarted.
No user sessions are running outdated binaries.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
APT finished elapsed=21.1s exit=0 timed_out=False
curl: (22) The requested URL returned error: 618
##[error]Process completed with exit code 22.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
