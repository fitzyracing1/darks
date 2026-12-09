<!-- dark-draft: LNPANDY/NX2Apple -->
<!-- draft-state: ready -->
# Upstream issue draft: LNPANDY/NX2Apple

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/LNPANDY/NX2Apple/issues/new
- **Stars:** 9520 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("tests", "Sync upstream")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/LNPANDY/NX2Apple/actions/runs/48135231850 — dark (conclusion: `failure`), 2026-12-08 18:51 UTC
- Dark since: 2026-12-08 18:51 UTC (first run of the current streak)
- Job / step: `Mac launcher (frontend, swift test)` → `Tests`
- Likely cause: shard-1 failed with exit code 1

<details><summary>End of the job log</summary>

```
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.055 (0.056) seconds
Test Suite 'NX2AppleTests.xctest' failed at 2026-12-08 19:15:08.476.
	 Executed 300 tests, with 19 tests skipped and 1 failure (0 unexpected) in 397.673 (397.755) seconds
Test Suite 'Selected tests' failed at 2026-12-08 19:15:08.476.
	 Executed 300 tests, with 19 tests skipped and 1 failure (0 unexpected) in 397.673 (397.758) seconds
Note: Some test targets reported failures:
  - NX2AppleTests (XCTest)
##[error]shard-1 failed with exit code 1
```

</details>

### Sync upstream (`.github/workflows/sync-upstream.yml`)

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
