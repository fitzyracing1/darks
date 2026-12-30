<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 16986 · **Generated:** 2026-12-30T06:43:41.127Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Extensions", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Extensions (`.github/workflows/publish-extensions.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52216465032 — dark (conclusion: `skipped`), 2026-12-28 03:23 UTC
- Dark since: 2026-12-28 03:23 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52687252618 — dark (conclusion: `failure`), 2026-12-30 05:30 UTC
- Dark since: 2026-12-29 22:55 UTC (first run of the current streak)
- Job / step: `checks` → `cargo deny check advisories`
- Likely cause: advisories FAILED

<details><summary>End of the job log</summary>

```
  ┌─ native/deny.toml:8:13
  │
8 │     { id = "RUSTSEC-2026-0620", reason = "curve25519-dalek 4.1.3 picks its AVX-512 backend only on a nightly compiler; the port builds on stable" },
  │             ━━━━━━━━━━━━━━━━━             ────────────────────────────────────────────────────────────────────────────────────────────────────── ignore reason
  │             │
  │             no crate matched advisory criteria
advisories FAILED
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
