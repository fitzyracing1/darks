<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 11673 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("ci", "Crypto X.509 Limbo vectors")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/51872387289 — dark (conclusion: `cancelled`), 2026-12-26 00:41 UTC
- Dark since: 2026-12-25 12:24 UTC (first run of the current streak)
- Likely cause: run cancelled

### Crypto X.509 Limbo vectors (`.github/workflows/crypto-limbo.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/51865492619 — dark (conclusion: `failure`), 2026-12-25 23:39 UTC
- Dark since: 2026-12-25 23:39 UTC (first run of the current streak)
- Job / step: `tls-limbo (pkg/tls)` → `Fetch and verify pinned C2SP/x509-limbo corpus`
- Likely cause: curl: (22) The requested URL returned error: 503

<details><summary>End of the job log</summary>

```
Running kernel seems to be up-to-date.
No services need to be restarted.
No containers need to be restarted.
No user sessions are running outdated binaries.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
blood-0.0.23-linux-x86_64.tar.gz (v0.0.23): SHA-256 OK (https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-linux-x86_64.tar.gz)
curl: (22) The requested URL returned error: 503
##[error]Process completed with exit code 22.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
