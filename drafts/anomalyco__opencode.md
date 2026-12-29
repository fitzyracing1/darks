<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 237550 · **Generated:** 2026-12-29T18:39:01.569Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-cli-rs", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/52519388936 — dark (conclusion: `failure`), 2026-12-29 12:21 UTC
- Dark since: 2026-12-29 06:26 UTC (first run of the current streak)
- Job / step: `check (linux)` → `Run tests`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
all doctests ran in 0.09s; merged doctests compilation took 0.09s
   Doc-tests opencode_util
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p opencode-tui --test all`
error: script "cargo" exited with code 101
##[error]Process completed with exit code 101.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/52520141056 — dark (conclusion: `failure`), 2026-12-29 12:25 UTC
- Dark since: 2026-12-29 12:25 UTC (first run of the current streak)
- Job / step: `build-node (darwin-arm64, blacksmith-6vcpu-macos-26)` → `Verify bundled models catalog`
- Likely cause: at /Users/runner/_work/opencode/opencode/packages/cli/script/catalog-smoke.ts:37:13 (packages/cli/script/catalog-smoke.ts:37)

<details><summary>End of the job log</summary>

```
34 | if (bundled.join("\n") !== fetched.join("\n")) {
35 |   const missing = fetched.filter((model) => !bundled.includes(model))
36 |   const extra = bundled.filter((model) => !fetched.includes(model))
37 |   throw new Error(
                 ^
error: /Users/runner/_work/opencode/opencode/packages/cli/dist/node/cli-node-darwin-arm64/bin/opencode2-node bundles a different models.dev catalog than /Users/runner/_work/_temp/in/models-catalog/api.json: missing ; ex…
      at /Users/runner/_work/opencode/opencode/packages/cli/script/catalog-smoke.ts:37:13
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
