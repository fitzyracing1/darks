<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9692 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942505614 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942505615 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
tar (GNU tar) 1.35
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Written by John Gilmore and Jay Fenlason.
Using curl to download mise
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942505682 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942506429 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Install poly`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

<details><summary>End of the job log</summary>

```
##[end-action id=__polylint_polylint.__run;outcome=success;conclusion=success;duration_ms=711]
##[start-action display=Run echo "$POLY_INSTALL_DIR" >> "$GITHUB_PATH";id=__polylint_polylint.__run_2]
##[end-action id=__polylint_polylint.__run_2;outcome=success;conclusion=success;duration_ms=9]
##[start-action display=Run "$POLY_INSTALL_DIR/poly" --version;id=__polylint_polylint.__run_3]
poly 0.36.1 (release build v0.36.1, release)
##[end-action id=__polylint_polylint.__run_3;outcome=success;conclusion=success;duration_ms=10]
##[start-action display=Run set -euo pipefail;id=__polylint_polylint.components-cache-key]
##[error]The operation was canceled.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942505735 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-12 06:37 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)` → `Run xberg-io/actions/setup-rust@v1`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
libprotoc 36.2
##[end-action id=__xberg-io_actions.__run_3;outcome=success;conclusion=success;duration_ms=10362]
##[start-action display=Resolve sccache mode;id=__xberg-io_actions.sccache-mode]
##[end-action id=__xberg-io_actions.sccache-mode;outcome=success;conclusion=success;duration_ms=100]
##[start-action display=Setup sccache;id=__xberg-io_actions.__mozilla-actions_sccache-action]
try to setup sccache version: v0.21.0
sccache download from url: https://github.com/mozilla/sccache/releases/download/v0.21.0/sccache-v0.21.0-aarch64-apple-darwin.tar.gz
##[error]The operation was canceled.
```

</details>

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942506026 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-12 06:37 UTC (first run of the current streak)
- Job / step: `docs / Build` → `Build site`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

<details><summary>End of the job log</summary>

```
06:37:59 [build] Rearranging server assets...
 generating static routes
06:38:04 [WARN] [content] The collection "i18n" does not exist or is empty. Please check your content config file for errors.
06:38:04   ├─ /_llms-txt/get-started.txt (+1.50s)
06:38:05   ├─ /_llms-txt/guides.txt (+5.78s)
06:38:11   ├─ /_llms-txt/concepts.txt (+221ms)
06:38:11   ├─ /_llms-txt/integrations.txt (+163ms)
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48942505604 — dark (conclusion: `cancelled`), 2026-12-12 06:37 UTC
- Dark since: 2026-12-12 06:37 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
ok   xberg-jni (default): 0 errors, 17 warnings, 860 licenses accepted
ok   xberg-wasm (default): 0 errors, 38 warnings, 746 licenses accepted
ok   xberg-swift (default): 0 errors, 13 warnings, 881 licenses accepted
ok   xberg-dart (default): 0 errors, 15 warnings, 881 licenses accepted
ok   xberg_nif (default): 0 errors, 19 warnings, 844 licenses accepted
ok   xberg-rb (default): 0 errors, 16 warnings, 854 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
