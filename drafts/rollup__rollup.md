<!-- dark-draft: rollup/rollup -->
<!-- draft-state: ready -->
# Upstream issue draft: rollup/rollup

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rollup/rollup/issues/new
- **Stars:** 26345 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on master since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/build-and-tests.yml`) on `master` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/rollup/rollup/actions/runs/51255974943 — dark (conclusion: `failure`), 2026-12-23 05:24 UTC
- Dark since: 2026-12-23 05:24 UTC (first run of the current streak)
- Job / step: `Lint and Audit` → `Lint`
- Likely cause: [lint:rust:nofix]     Checking console_error_panic_hook v0.1.7

<details><summary>End of the job log</summary>

```
[lint:rust:nofix]     Checking js-sys v0.3.107
[lint:rust:nofix]    Compiling napi-derive v3.8.0
[lint:rust:nofix]     Checking mimalloc-safe v0.2.1
[lint:js:nofix] npm run lint:js:nofix exited with code 0
[lint:rust:nofix]     Checking bindings_wasm v0.0.0 (/home/runner/work/rollup/rollup/rust/bindings_wasm)
[lint:rust:nofix]     Finished `dev` profile [unoptimized + debuginfo] target(s) in 50.83s
[lint:rust:nofix] npm run lint:rust:nofix exited with code 0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rollup!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
