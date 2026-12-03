<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 230847 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("nightly-beta", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47076755683 — dark (conclusion: `failure`), 2026-12-03 09:30 UTC
- Dark since: 2026-12-03 09:30 UTC (first run of the current streak)
- Job / step: `dispatch` → `Dispatch beta test runs`
- Likely cause: could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Complete job name: dispatch
could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)
##[error]Process completed with exit code 1.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47107422058 — dark (conclusion: `failure`), 2026-12-03 12:37 UTC
- Dark since: 2026-12-03 12:37 UTC (first run of the current streak)
- Job / step: `publish-desktop` → `Publish`
- Likely cause: Could not resolve R2 credentials

<details><summary>End of the job log</summary>

```
verified sign-desktop-windows-installer (ef0d2a20ed826c512b6bb06e0289cdbaaa296e2ed861d4b76f2668ea40a133ad)
verified sign-macos (e84d4dac8bca4dde6086cda7886dfaf1093e46734b11624e6300946d5cdbc591)
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=2855]
Assuming role with OIDC
Authenticated as assumedRoleId AROAYZO3B27FUYMQNGPWP:opencode-47107422058
##[notice]Cloudflare token ready; expires 2026-12-03T13:35:08Z
curl: (35) Recv failure: Connection reset by peer
##[error]Could not resolve R2 credentials
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
