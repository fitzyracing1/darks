<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19893 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on develop ("check-externals", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `develop` have been dark recently. Details below, in case they're useful:

### check-externals (`.github/workflows/check-externals.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/48462353086 — dark (conclusion: `failure`), 2026-12-10 03:10 UTC
- Dark since: 2026-12-10 03:10 UTC (first run of the current streak)
- Job / step: `check-externals (nightly)` → `Run check-externals`
- Likely cause: libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'

<details><summary>End of the job log</summary>

```
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/qdrant_client/qdrant_remote.py:288: UserWarning: Failed to obtain server version. Unable to check client-server compatibilit…
  show_warning(
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/torch/jit/_script.py:362: DeprecationWarning: `torch.jit.script_method` is deprecated. Please switch to `torch.compile` or `…
  warnings.warn(
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/torch/jit/_script.py:1480: DeprecationWarning: `torch.jit.script` is deprecated. Please switch to `torch.compile` or `torch.…
  warnings.warn(
libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/48664058918 — dark (conclusion: `failure`), 2026-12-10 22:36 UTC
- Dark since: 2026-12-10 22:36 UTC (first run of the current streak)
- Job / step: `Build / macOS (ARM64)` → `Test`
- Likely cause: [OUTPUT] Message: Python error 1

<details><summary>End of the job log</summary>

```
[OUTPUT] ../../packages/ai/tests/ai/modules/mcp/test_apps.py::test_server_reports_nonempty_version
[STARTED] └ node-test-server:teardown
[OUTPUT] Stopping server...
[OUTPUT] PASSED [ 52%]
[OUTPUT] ../../packages/ai/tests/ai/modules/mcp/test_apps.py::test_ui_resource_csp_stamped_when_origin_known
[OUTPUT] PASSED
[OUTPUT] Server stopped
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
