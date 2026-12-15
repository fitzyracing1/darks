<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233310 · **Generated:** 2026-12-15T18:42:40.101Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check-cli-rs", "check-test", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49611041971 — dark (conclusion: `failure`), 2026-12-15 18:07 UTC
- Dark since: 2026-12-15 12:26 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run cargo test --locked --workspace --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test result: ok. 0 passed; 0 failed; 2 ignored; 0 measured; 0 filtered out; finished in 0.00s
all doctests ran in 0.10s; merged doctests compilation took 0.10s
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p opencode-tui --test all`
error: script "cargo" exited with code 101
##[error]Process completed with exit code 101.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49614848328 — dark (conclusion: `failure`), 2026-12-15 18:26 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …

<details><summary>End of the job log</summary>

```
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:611
Line |
 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …
     |        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Web bundle size budget exceeded: app_bg.wasm raw size 33.55 MiB
     | (35,179,222 B) exceeded WASM_BUDGET_RAW_MB=33.50 MiB; app_bg.wasm.br
     | size 10.01 MiB (10,500,705 B) exceeded WASM_BUDGET_BR_MB=10.00 MiB
##[error]Process completed with exit code 1.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49540804404 — dark (conclusion: `failure`), 2026-12-15 12:32 UTC
- Dark since: 2026-12-15 12:32 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
