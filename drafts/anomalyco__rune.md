<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10361 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on dev ("www", "check", "clippy", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909090783 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `build` → `Set up job`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/checkout@v5' (SHA:fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09)
Download action repository 'aws-actions/configure-aws-credentials@e1253824e5c10ff9df46874f81ed3ec929e19cfd' (SHA:e1253824e5c10ff9df46874f81ed3ec929e19cfd)
##[error]A task was canceled.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909083704 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Likely cause: run cancelled

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909083684 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-11 17:37 UTC (first run of the current streak)
- Job / step: `clippy` → `Set up job`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/checkout@v5' (SHA:fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09)
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909090739 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-11 17:37 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

### android (`.github/workflows/android.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909083728 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-12 00:53 UTC (first run of the current streak)
- Job / step: `apk` → `Set up job`
- Likely cause: Canceling since a higher priority waiting request for android-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
Contents: read
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Getting action download info
##[error]A task was canceled.
```

</details>

### file size (`.github/workflows/file-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48909083812 — dark (conclusion: `cancelled`), 2026-12-12 00:53 UTC
- Dark since: 2026-12-12 00:53 UTC (first run of the current streak)
- Job / step: `size` → `Set up job`
- Likely cause: Canceling since a higher priority waiting request for file-size-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
Contents: read
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Getting action download info
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
