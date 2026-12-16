<!-- dark-draft: LNPANDY/NX2Apple -->
<!-- draft-state: ready -->
# Upstream issue draft: LNPANDY/NX2Apple

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/LNPANDY/NX2Apple/issues/new
- **Stars:** 10422 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Daily health check (`.github/workflows/daily-health.yml`): [issue #1943](https://github.com/LNPANDY/NX2Apple/issues/1943) "Daily health check failed 2026-12-15", [issue #1902](https://github.com/LNPANDY/NX2Apple/issues/1902) "Daily health check failed 2026-12-10"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sync upstream" workflow failing on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sync upstream** workflow (`.github/workflows/sync-upstream.yml`) on `main` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/LNPANDY/NX2Apple/actions/runs/49652825034 — dark (conclusion: `failure`), 2026-12-15 21:33 UTC
- Dark since: 2026-12-15 21:33 UTC (first run of the current streak)
- Job / step: `publish-experimental` → `Main's tests must be green`
- Likely cause: tests.yml on main is not green: not publishing

<details><summary>End of the job log</summary>

```
Downloading pycparser-3.12-py3-none-any.whl (62 kB)
Installing collected packages: pycparser, cffi, cryptography
Successfully installed cffi-2.1.1 cryptography-46.0.3 pycparser-3.12
[notice] A new release of pip is available: 26.3 -> 26.3.1
[notice] To update, run: pip install --upgrade pip
ENGINE_SIGNING_KEY matches frontend/engine-signing.pub (PVCqIahW5HtyZPq76zTSFBa+lK2bB2dKWScyb/4R3tY=)
latest tests.yml on main: none
##[error]tests.yml on main is not green: not publishing
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining NX2Apple!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
