<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9676 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI E2E", "CI Lint")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48057750753 — dark (conclusion: `failure`), 2026-12-08 12:15 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: [rust:test:ci] ERROR task failed

<details><summary>End of the job log</summary>

```
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/cow-root  145G   54G   91G  38% /
Cargo environment:
cargo 1.100.0 (3acc79c0c 2026-11-05)
rustc 1.100.0 (0ef1bc386 2026-11-09)
Finished in 7129.28s
[rust:test:ci] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48057750829 — dark (conclusion: `failure`), 2026-12-08 12:15 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (wasm)` → `Run e2e tests`
- Likely cause: [wasm:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[wasm]
[wasm]
[wasm] ::error file=/home/runner/work/xberg/xberg/e2e/wasm/tests/contract.test.ts,title=tests/contract.test.ts > contract > pdf_hierarchy_config%3A Extracts PDF heading hierarchy with bounding boxes,line=339,column=2::E…
[wasm] [ELIFECYCLE] Test failed. See above for more details.
ERROR test failed: wasm — Command failed: cd e2e/wasm && pnpm --config.minimumReleaseAge=0 test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
ERROR Command failed: cd e2e/wasm && pnpm --config.minimumReleaseAge=0 test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
[wasm:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48120118072 — dark (conclusion: `failure`), 2026-12-08 17:35 UTC
- Dark since: 2026-12-08 11:01 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
1 file will change.
  4,886 files checked
  1,747 files skipped: 1,746 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  81 files and 50 directories excluded by config
  218 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
