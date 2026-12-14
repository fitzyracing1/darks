<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 52431 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49210537598 — dark (conclusion: `failure`), 2026-12-14 04:11 UTC
- Dark since: 2026-12-12 16:19 UTC (first run of the current streak)
- Job / step: `engine` → `Check background pause budget and lifecycle grants`
- Likely cause: FAILED (failures=1)

<details><summary>End of the job log</summary>

```
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                     sorted(dart_channels - ios_channels - exceptions))
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: {'dsh/phone/settings_observing'} is not false : ['dsh/phone/settings_observing']
----------------------------------------------------------------------
Ran 6 tests in 0.471s
FAILED (failures=1)
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49210537495 — dark (conclusion: `failure`), 2026-12-14 04:11 UTC
- Dark since: 2026-12-14 04:11 UTC (first run of the current streak)
- Job / step: `Runtime, bridge and memory replay` → `Unit tests`
- Likely cause: expected: 'log-only title',

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: null,
    expected: 'log-only title',
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
