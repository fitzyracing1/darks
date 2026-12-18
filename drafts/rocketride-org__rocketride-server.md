<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19844 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on develop ("check-externals", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `develop` have been dark recently. Details below, in case they're useful:

### check-externals (`.github/workflows/check-externals.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50214741993 — dark (conclusion: `failure`), 2026-12-18 03:07 UTC
- Dark since: 2026-12-10 03:10 UTC (first run of the current streak)
- Job / step: `check-externals (nightly)` → `Run check-externals`
- Likely cause: libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'

<details><summary>End of the job log</summary>

```
/tmp/rr-env-co04rzy6/site-libs/num2words/lang_PT_BR.py:170: SyntaxWarning: invalid escape sequence '\s'
  result = re.sub('\s+', ' ', result)
/tmp/rr-env-co04rzy6/site-libs/torch/jit/_script.py:362: DeprecationWarning: `torch.jit.script_method` is deprecated. Please switch to `torch.compile` or `torch.export`.
  warnings.warn(
/tmp/rr-env-co04rzy6/site-libs/torch/jit/_script.py:1480: DeprecationWarning: `torch.jit.script` is deprecated. Please switch to `torch.compile` or `torch.export`.
  warnings.warn(
libc++abi: terminating due to uncaught exception of type pybind11::attribute_error: module 'matplotlib.ft2font' has no attribute '__path__'
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50230942436 — dark (conclusion: `failure`), 2026-12-18 05:16 UTC
- Dark since: 2026-12-18 00:09 UTC (first run of the current streak)
- Job / step: `Build / macOS (ARM64)` → `Test`
- Likely cause: Error: The downloaded engine in dist/server is of signature c50c7c1a58472147; these sources give 0911cb4d6a3fdacb.

<details><summary>End of the job log</summary>

```
  git diff node/parse:  nodes/src/nodes/parse/README.md | 9 +++++++++
  git diff node/parse:  1 file changed, 9 insertions(+)
This run downloaded its engine and is not set up to compile one. A step of the run changed the sources the engine signature covers; that step has to stop writing there.
    at explainStaleEngine (/Users/runner/work/rocketride-server/rocketride-server/packages/server/scripts/tasks.js:457:9)
    at async Object.run (/Users/runner/work/rocketride-server/rocketride-server/packages/server/scripts/tasks.js:964:4)
    at async Task.task [as taskFn] (/Users/runner/work/rocketride-server/rocketride-server/scripts/lib/action-runner.js:156:20)
    at async Task.run (/Users/runner/work/rocketride-server/rocketride-server/node_modules/.pnpm/listr2@9.0.5/node_modules/listr2/dist/index.cjs:1936:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
