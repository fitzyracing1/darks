<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9656 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI Lint", "CI Integrations", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47443139640 — dark (conclusion: `cancelled`), 2026-12-04 23:00 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (pdf)` → `Run actions/checkout@v7`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
 * [new ref]         ad0ea57624b95657538d2971b22878fdd44eff32 -> origin/main
  origin/main
ad0ea57624b95657538d2971b22878fdd44eff32
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
Submodule 'test_documents' (https://github.com/xberg-io/test_documents.git) registered for path 'test_documents'
Cloning into '/home/runner/work/xberg/xberg/test_documents'...
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47443267665 — dark (conclusion: `failure`), 2026-12-04 23:01 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
1 file will change.
  4,812 files checked
  1,749 files skipped: 1,748 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  81 files and 50 directories excluded by config
  217 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47443139707 — dark (conclusion: `cancelled`), 2026-12-04 23:00 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Rust cache paths:
  ~/.cargo/registry/index
  ~/.cargo/registry/cache
  ~/.cargo/git/db
  target/
##[end-action id=__xberg-io_actions.__run_6;outcome=success;conclusion=success;duration_ms=19]
##[start-action display=Cache Rust build artifacts;id=__xberg-io_actions.cache-rust]
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47443139823 — dark (conclusion: `cancelled`), 2026-12-04 23:00 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Processing triggers for libc-bin (2.39-0ubuntu8.12) ...
Running kernel seems to be up-to-date.
No services need to be restarted.
No containers need to be restarted.
No user sessions are running outdated binaries.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
libprotoc 3.21.12
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
