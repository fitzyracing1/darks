<!-- dark-draft: zortos293/Lichii -->
<!-- draft-state: ready -->
# Upstream issue draft: zortos293/Lichii

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zortos293/Lichii/issues/new
- **Stars:** 10730 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on nx2 ("build-check", "release-binaries")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `nx2` have been dark recently. Details below, in case they're useful:

### build-check (`.github/workflows/build-check.yml`)

- Latest run on `nx2`: https://github.com/zortos293/Lichii/actions/runs/48000031371 — dark (conclusion: `failure`), 2026-12-08 06:10 UTC
- Dark since: 2026-12-07 23:47 UTC (first run of the current streak)
- Job / step: `Windows clang-cl production build and tests` → `Run tests`
- Likely cause: 5 - tests (Failed)

<details><summary>End of the job log</summary>

```
Total Test time (real) = 117.55 sec
The following tests did not run:
	 11 - log_file_lock_live (Skipped)
	 12 - log_file_lock_third (Skipped)
	 13 - log_file_lock_full (Skipped)
The following tests FAILED:
	  5 - tests (Failed)
##[error]Process completed with exit code 8.
```

</details>

### release-binaries (`.github/workflows/release-binaries.yml`)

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
