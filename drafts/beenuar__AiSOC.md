<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 8662 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Images", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/46546243411 — dark (conclusion: `failure`), 2026-12-01 00:33 UTC
- Dark since: 2026-11-30 23:26 UTC (first run of the current streak)
- Job / step: `manifest (osquery-tls)` → `Install syft`
- Likely cause: [error] failed to install syft

<details><summary>End of the job log</summary>

```
[info] checking github for release tag='v1.18.1'
[info] fetching release script for tag='v1.18.1'
[info] checking github for release tag='v1.18.1'
[info] using release tag='v1.18.1' version='1.18.1' os='linux' arch='amd64'
[error] received HTTP status=618 for url='https://github.com/anchore/syft/releases/download/v1.18.1/syft_1.18.1_checksums.txt'
[error] could not download asset for os='linux' arch='amd64' format='tar.gz'
[error] failed to install syft
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/46536709446 — dark (conclusion: `failure`), 2026-11-30 23:26 UTC
- Dark since: 2026-11-30 23:26 UTC (first run of the current streak)
- Job / step: `Python — Tests` → `Run API tests (unit + GraphQL schema)`
- Likely cause: = 1 failed, 5769 passed, 330 skipped, 1 xfailed, 192 warnings in 1084.68s (0:18:04) =

<details><summary>End of the job log</summary>

```
tests/test_sso_provisioning.py::TestTheVerifiedEmailClaim::test_everything_else_is_not[value8]
  tests/test_sso_provisioning.py:270: PytestWarning: The test <Function test_everything_else_is_not[value8]> is marked with '@pytest.mark.asyncio' but it is not an async function. Please remove the asyncio mark. If the …
    @pytest.mark.parametrize("value", [None, False, "false", "", "no", 0, "maybe", [], {}])
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_usage_metering.py::TestTheQuotaAndTheUsageScreenCountTheSameThing::test_the_quota_and_the_meter_agree_on_the_same_rows - assert 0 == 3
= 1 failed, 5769 passed, 330 skipped, 1 xfailed, 192 warnings in 1084.68s (0:18:04) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
