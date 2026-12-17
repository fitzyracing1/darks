<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 191548 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Warm shared CI platform caches" workflow getting cancelled on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Warm shared CI platform caches** workflow (`.github/workflows/ci-cache-warmup-platforms.yml`) on `main` has been getting cancelled since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/50082198925 — dark (conclusion: `cancelled`), 2026-12-17 14:58 UTC
- Dark since: 2026-12-17 14:58 UTC (first run of the current streak)
- Job / step: `warm-platforms / warm-linux-runtime (ubuntu-24.04-arm)` → `Run ./.github/actions/prepare-wayland-clipboard`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
#6 559.6 Get:65 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libjpeg-turbo8 arm64 2.0.3-0ubuntu1.20.04.3 [101 kB]
#6 561.4 Get:66 http://mirrors.mit.edu/ubuntu-ports focal/main arm64 libjpeg8 arm64 8c-2ubuntu8 [2198 B]
#6 564.6 Get:67 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libjbig0 arm64 2.1-3.1ubuntu0.20.04.1 [25.8 kB]
#6 567.1 Get:68 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libwebp6 arm64 0.6.1-2ubuntu0.20.04.3 [167 kB]
#6 568.5 Get:69 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libtiff5 arm64 4.1.0+git191117-2ubuntu0.20.04.14 [153 kB]
#6 569.9 Get:70 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libgdk-pixbuf2.0-common all 2.40.0+dfsg-3ubuntu0.5 [4628 B]
#6 571.4 Get:71 http://mirrors.mit.edu/ubuntu-ports focal-updates/main arm64 libgdk-pixbuf2.0-0 arm64 2.40.0+dfsg-3ubuntu0.5 [156 kB]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
