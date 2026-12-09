<!-- dark-draft: LNPANDY/NX2Apple -->
<!-- draft-state: ready -->
# Upstream issue draft: LNPANDY/NX2Apple

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/LNPANDY/NX2Apple/issues/new
- **Stars:** 9559 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sync upstream" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sync upstream** workflow (`.github/workflows/sync-upstream.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/LNPANDY/NX2Apple/actions/runs/48166425323 — dark (conclusion: `failure`), 2026-12-08 21:32 UTC
- Dark since: 2026-12-08 21:32 UTC (first run of the current streak)
- Job / step: `publish-experimental` → `Main's tests must be green`
- Likely cause: tests.yml on main is not green: not publishing

<details><summary>End of the job log</summary>

```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 4.5/4.5 MB 73.4 MB/s  0:00:00
Downloading cffi-2.1.1-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (221 kB)
Downloading pycparser-3.12-py3-none-any.whl (62 kB)
Installing collected packages: pycparser, cffi, cryptography
Successfully installed cffi-2.1.1 cryptography-46.0.3 pycparser-3.12
ENGINE_SIGNING_KEY matches frontend/engine-signing.pub (PVCqIahW5HtyZPq76zTSFBa+lK2bB2dKWScyb/4R3tY=)
latest tests.yml on main: failure
##[error]tests.yml on main is not green: not publishing
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining NX2Apple!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
