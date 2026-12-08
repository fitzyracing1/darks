<!-- dark-draft: zortos293/Lichii -->
<!-- draft-state: ready -->
# Upstream issue draft: zortos293/Lichii

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zortos293/Lichii/issues/new
- **Stars:** 10747 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release-binaries" workflow failing on nx2 since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release-binaries** workflow (`.github/workflows/release-binaries.yml`) on `nx2` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `nx2`: https://github.com/zortos293/Lichii/actions/runs/47978651629 — dark (conclusion: `failure`), 2026-12-08 03:25 UTC
- Dark since: 2026-12-08 03:25 UTC (first run of the current streak)
- Job / step: `linux-aarch64 binary` → `Build`
- Likely cause: ninja: build stopped: subcommand failed.

<details><summary>End of the job log</summary>

```
/home/runner/work/Lichii/Lichii/src/video_core/engines/kepler_compute.cpp:2162:6: error: no previous declaration for ‘bool Tegra::Engines::PlaceNativeQmdWrites(VideoCommon::GpuSplit&, const VideoCommon::FrontQmdView&, c…
 2162 | bool PlaceNativeQmdWrites(VideoCommon::GpuSplit& split, const VideoCommon::FrontQmdView& qmd_view,
      |      ^~~~~~~~~~~~~~~~~~~~
cc1plus: some warnings being treated as errors
[1100/2277] Building CXX object src/video_core/CMakeFiles/video_core.dir/host1x/gpu_device_memory_manager.cpp.o
[1101/2277] Building CXX object src/video_core/CMakeFiles/video_core.dir/host1x/nvdec.cpp.o
ninja: build stopped: subcommand failed.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Lichii!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
