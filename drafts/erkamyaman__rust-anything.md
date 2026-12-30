<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18805 · **Generated:** 2026-12-30T06:43:41.127Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "contributor cards")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/52621053103 — dark (conclusion: `cancelled`), 2026-12-29 21:48 UTC
- Dark since: 2026-12-29 19:14 UTC (first run of the current streak)
- Likely cause: run cancelled

### contributor cards (`.github/workflows/contributor-cards.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/52621811217 — dark (conclusion: `failure`), 2026-12-29 21:53 UTC
- Dark since: 2026-12-29 21:48 UTC (first run of the current streak)
- Job / step: `cards` → `Refresh cards`
- Likely cause: No VM guests are running outdated hypervisor (qemu) binaries on this host.

<details><summary>End of the job log</summary>

```
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet, checking again in a minute
Valltron not in the contributors list yet; GitHub can lag, rerun later
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
