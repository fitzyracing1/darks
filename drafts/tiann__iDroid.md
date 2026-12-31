<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 24570 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("GPU patches", "APK")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GPU patches (`.github/workflows/gpu-patches.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/52960588104 — dark (conclusion: `cancelled`), 2026-12-31 11:59 UTC
- Dark since: 2026-12-31 10:44 UTC (first run of the current streak)
- Job / step: `series (metal2vulkan)` → `Each commit compiles`
- Likely cause: Canceling since a higher priority waiting request for gpu-patches-refs/heads/main exists

<details><summary>End of the job log</summary>

```
metal2vulkan 70 ok    Keep declared write usage on two-plane XR10 surfaces
metal2vulkan 71 ok    Runtime: record passes inline in dynamic rendering on PowerVR build 6967606
metal2vulkan 72 ok    Place Shared heap images separately when the image excludes the Shared type
metal2vulkan 73 ok    Use in-place XR blending past the dual-source attachment limit
metal2vulkan 74 ok    The input attachment reads row covers every Qualcomm driver
metal2vulkan 75 ok    Count an asynchronous copy's loops in 32 bits
metal2vulkan 76 ok    Runtime: avoid optimal color compression on one Mali r56p0 build
##[error]The operation was canceled.
```

</details>

### APK (`.github/workflows/apk.yml`)

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/52961672128 — dark (conclusion: `cancelled`), 2026-12-31 12:07 UTC
- Dark since: 2026-12-31 12:07 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
