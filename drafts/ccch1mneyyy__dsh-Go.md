<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 36101 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("iOS compile", "CI", "OHOS compile")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46715977578 — dark (conclusion: `cancelled`), 2026-12-01 18:32 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Job / step: `engine`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46716003868 — dark (conclusion: `cancelled`), 2026-12-01 18:32 UTC
- Dark since: 2026-12-01 18:02 UTC (first run of the current streak)
- Likely cause: run cancelled

### OHOS compile (`.github/workflows/ohos-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46715977611 — dark (conclusion: `cancelled`), 2026-12-01 18:32 UTC
- Dark since: 2026-12-01 18:32 UTC (first run of the current streak)
- Job / step: `compile` → `Run actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
- Likely cause: Canceling since a higher priority waiting request for ohos-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1' (SHA:3d3c42e5aac5ba805825da76410c181273ba90b1)
Download action repository 'actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9' (SHA:55cc8345863c7cc4c66a329aec7e433d2d1c52a9)
Download action repository 'actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9' (SHA:cf430e030ddbb5b0abf93d22962f4752f3646cd9)
Complete job name: compile
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
