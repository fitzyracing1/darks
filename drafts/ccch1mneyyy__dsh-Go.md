<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 53934 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow failing on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been failing since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49286055609 — dark (conclusion: `failure`), 2026-12-14 12:27 UTC
- Dark since: 2026-12-12 16:19 UTC (first run of the current streak)
- Job / step: `phone-protocol` → `Check the shared phone native owner without Apple services`
- Likely cause: FAILED (failures=1)

<details><summary>End of the job log</summary>

```
Traceback (most recent call last):
  File "/home/runner/work/dsh-Go/dsh-Go/tooling/ios/test-channel-contract.py", line 34, in test_every_new_shared_channel_has_ios_or_an_explicit_platform_exception
    self.assertFalse(dart_channels - ios_channels - exceptions,
AssertionError: {'dsh/phone/settings_observing'} is not false : ['dsh/phone/settings_observing']
----------------------------------------------------------------------
Ran 6 tests in 0.114s
FAILED (failures=1)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
