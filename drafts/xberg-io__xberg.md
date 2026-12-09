<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9676 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48222531631 — dark (conclusion: `failure`), 2026-12-09 03:39 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Fetch test_documents fixtures`
- Likely cause: test_documents/corpus.lock.json not found. Is the test_documents submodule checked out (actions/checkout with 'submodules: true' or a dedicated checkout step)?

<details><summary>End of the job log</summary>

```
[command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "sh -c \"git config --local --name-only --get-regexp 'url\.https\:\/\/github\.com\/\.insteadOf' && git config --local --unset-all 'url.https://gi…
[command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --show-origin --name-only --get-regexp remote.origin.url"
[command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --add 'url.https://github.com/.insteadOf' 'git@github.com:'"
[command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --add 'url.https://github.com/.insteadOf' 'org-241328462@github.com:'"
[command]"C:\Program Files\Git\bin\git.exe" log -1 --format=%H
f5fdb6c87aef043fadb33c977423280f8e5b2a1e
##[start-action display=Validate manifest exists;id=__xberg-io_actions.__run]
##[error]test_documents/corpus.lock.json not found. Is the test_documents submodule checked out (actions/checkout with 'submodules: true' or a dedicated checkout step)?
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48222531292 — dark (conclusion: `cancelled`), 2026-12-09 03:39 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build CLI`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling jotdown v0.10.0
   Compiling xberg-cli v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling similar v3.2.1
   Compiling clap_complete v4.6.12
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48229501341 — dark (conclusion: `failure`), 2026-12-09 04:34 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Focused pdf-ocr` → `Verify Khmer recovery with the implicit Paddle fallback enabled`
- Likely cause: test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 9397 filtered out; finished in 0.00s

<details><summary>End of the job log</summary>

```
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 9396 filtered out; finished in 0.23s
Focused pdf-sparse-paddle suite passed 16 exact tests
Finished in 346.22s
    Finished `test` profile [unoptimized] target(s) in 0.44s
     Running unittests src/lib.rs (target/debug/build/xberg/ec028c16a482bb0f/out/xberg-ec028c16a482bb0f)
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 9397 filtered out; finished in 0.00s
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48222531271 — dark (conclusion: `cancelled`), 2026-12-09 03:39 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling http-body v1.1.0
   Compiling strsim v0.11.1
   Compiling ident_case v1.0.1
   Compiling const-oid v0.10.3
   Compiling digest v0.11.3
   Compiling tinystr v0.8.5
   Compiling rand_distr v0.5.1
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
