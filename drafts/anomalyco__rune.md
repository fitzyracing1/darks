<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10856 · **Generated:** 2026-12-16T12:38:08.964Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("Linux and Windows tests", "macOS tests", "check", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49772058270 — dark (conclusion: `failure`), 2026-12-16 10:11 UTC
- Dark since: 2026-12-15 18:48 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, and motion stability tests (WARP)`
- Likely cause: process didn't exit successfully: 'C:\Users\runneradmin\.rustup\toolchains\1.99.1-x86_64-pc-windows-msvc\bin\rustc.exe --crate-name rune --edition=2024 crates\rune\src\lib.rs --error-format=json --json=diagnostic-render…

<details><summary>End of the job log</summary>

```
rustc-LLVM ERROR: out of memory
Allocation failed
warning: `rune` (lib test) generated 42 warnings (11 duplicates) (run `cargo fix --lib -p rune --tests` to apply 14 suggestions)
error: could not compile `rune` (lib test); 42 warnings emitted
Caused by:
  process didn't exit successfully: `C:\Users\runneradmin\.rustup\toolchains\1.99.1-x86_64-pc-windows-msvc\bin\rustc.exe --crate-name rune --edition=2024 crates\rune\src\lib.rs --error-format=json --json=diagnostic-rend…
error: command `'C:\Users\runneradmin\.rustup\toolchains\1.99.1-x86_64-pc-windows-msvc\bin\cargo.exe' '--color=auto' test --no-run '--message-format=json-render-diagnostics' '--package=rune' '--features=rune/speech,rune…
##[error]Process completed with exit code 1.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49770942058 — dark (conclusion: `failure`), 2026-12-16 10:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: creating test list failed

<details><summary>End of the job log</summary>

```
  CFR[2] f3 1-tick-before-end -1 | seek=0.999939 from=0.75 step=-1 -> got=0.50 (k=2) want=0.50 (k=2) pushes=1
  CFR[1] step-after-step    | step=+1 -> got=0.25 want=0.25 pushes=1
  CFR[1] step-after-step    | step=+1 -> got=0.50 want=0.50 pushes=1
  CFR[1] step-after-step    | step=+1 -> got=0.75 want=0.75 pushes=1
  CFR[1] step-after-step    | step=-1 -> got=0.50 want=0.50 pushes=1
  CFR[1] step-after-step    | step=-1 -> got=0.25 want=0.25 pushes=1
  CFR[1] step-after-step    | step=-1 -> got=0.00 want=0.00 pushes=1
##[error]Process completed with exit code 104.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49796384283 — dark (conclusion: `cancelled`), 2026-12-16 12:27 UTC
- Dark since: 2026-12-16 11:35 UTC (first run of the current streak)
- Job / step: `wasm-check-companions`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49796384172 — dark (conclusion: `cancelled`), 2026-12-16 12:27 UTC
- Dark since: 2026-12-16 12:22 UTC (first run of the current streak)
- Job / step: `clippy` → `Run actions/checkout@v5`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/rune/rune/.git/
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
