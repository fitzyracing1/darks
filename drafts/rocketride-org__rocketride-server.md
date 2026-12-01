<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19945 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on develop ("check-externals", "Sync LLM Models", "OS Matrix — compile + test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `develop` have been dark recently. Details below, in case they're useful:

### check-externals (`.github/workflows/check-externals.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/46566810709 — dark (conclusion: `failure`), 2026-12-01 03:12 UTC
- Dark since: 2026-11-19 03:09 UTC (first run of the current streak)
- Job / step: `check-externals (nightly)` → `Run check-externals`
- Likely cause: libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'

<details><summary>End of the job log</summary>

```
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/torch/jit/_script.py:362: DeprecationWarning: `torch.jit.script_method` is deprecated. Please switch to `torch.compile` or `…
  warnings.warn(
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/torch/jit/_script.py:1480: DeprecationWarning: `torch.jit.script` is deprecated. Please switch to `torch.compile` or `torch.…
  warnings.warn(
/home/runner/work/rocketride-server/rocketride-server/dist/server/lib/python3.12/site-packages/peft/import_utils.py:52: FutureWarning: Support for Transformers < 5.6 is deprecated in PEFT and will be removed in the next…
  warnings.warn(
libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'
##[error]Process completed with exit code 1.
```

</details>

### Sync LLM Models (`.github/workflows/sync-models.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/46356995194 — dark (conclusion: `failure`), 2026-11-30 05:02 UTC
- Dark since: 2026-11-30 05:02 UTC (first run of the current streak)
- Job / step: `sync` → `Fail if a sync step reported findings`
- Likely cause: A sync step exited non-zero — a provider failed to sync, or the catalogue gate found a profile sending its context window as max_tokens. See the step logs and the PR body.

<details><summary>End of the job log</summary>

```
- `llm_anthropic` — `claude-sonnet-4-6` (128,000 / 128,000)
### Profiles with `modelOutputTokens` equal to `modelTotalTokens`
Legitimate where the provider has no separate completion limit. Confirm one by adding it to `model_output_tokens.overrides`.
- `llm_deepseek` — `deepseek-flash` (393,216)
- `llm_xai` — `grok-4-20-0309-non-reasoning` (1,000,000)
- `llm_xai` — `grok-4-20-0309-reasoning` (1,000,000)
- `llm_mistral` — `codestral-latest` (8,191)
##[error]Process completed with exit code 1.
```

</details>

### OS Matrix — compile + test (`.github/workflows/os-matrix.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/46589113839 — dark (conclusion: `failure`), 2026-12-01 06:16 UTC
- Dark since: 2026-12-01 06:16 UTC (first run of the current streak)
- Job / step: `ubuntu:22.04` → `Build engine (vcpkg from source)`
- Likely cause: curl: (22) The requested URL returned error: 618

<details><summary>End of the job log</summary>

```
Error: Command failed (exit 1):
Downloading vcpkg-glibc...
curl: (22) The requested URL returned error: 618
    at ChildProcess.<anonymous> (/__w/rocketride-server/rocketride-server/scripts/lib/exec.js:266:12)
    at ChildProcess.emit (node:events:524:28)
    at maybeClose (node:internal/child_process:1104:16)
    at ChildProcess._handle.onexit (node:internal/child_process:304:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
